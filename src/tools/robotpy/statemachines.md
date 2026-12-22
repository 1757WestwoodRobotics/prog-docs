# State Machines & Multi-Subsystem Coordination

## Why Do We Need a State Machine?

Earlier in [Subsystems](subsystem.md) and [Command Groups](commandgroups.md), we saw how one command controls one mechanism, or how `ParallelCommandGroup` runs two independent mechanisms at the same time.

On a real competition robot, though, mechanisms often **share physical space**. Consider a classic robot with three subsystems:
1. An **Elevator** that moves up and down,
2. A **Wrist** that pivots out over the bumper or tucks inside the robot frame, and
3. An **Intake** with rollers to grab and spit out game pieces.

If the driver presses **"Score High"** while the wrist is tucked inside the robot, blindly running the elevator and wrist at the same time can **smash the wrist straight into the bumper or frame**.

A **State Machine** (often called a **Superstructure**) solves this by:
- Naming every valid robot pose as a single **State** (for example: `STOW`, `INTAKE`, `SCORE_LOW`, `SCORE_HIGH`),
- Ensuring the robot only targets **one state at a time**, and
- Enforcing **safe ordering** when moving between states (for example: *"lift elevator clear of the bumper first, wait until it is safe, then pivot the wrist"*).

```mermaid
flowchart TD
    S["STOW (Elevator down, Wrist tucked)"] -->|"Request INTAKE"| S1["Step 1: Raise Elevator to clearance"]
    S1 -->|"WaitUntilCommand: Elevator >= SAFE_HEIGHT"| S2["Step 2: Pivot Wrist out & spin Intake"]
    S2 -->|"Piece detected / Stow requested"| S3["Step 1: Tuck Wrist inside frame"]
    S3 -->|"WaitUntilCommand: Wrist is tucked"| S

    S -->|"Request SCORE_HIGH"| H1["Step 1: Raise Elevator to L3"]
    H1 -->|"WaitUntilCommand: Elevator >= SAFE_HEIGHT"| H2["Step 2: Pivot Wrist to scoring angle"]
    H2 -->|"Stow requested"| S3
```

---

## Bite 1: Defining Robot States with `Enum`

Why use Python's `Enum` instead of strings like `"intake"` or integers like `2`?
- **No typos:** Misspelling `"intke"` silently fails at runtime; `RobotState.INTKE` is caught immediately by your editor and type checker.
- **Autocomplete:** Typing `RobotState.` lists every valid pose on the robot.
- **Clean telemetry:** You can log `state.name` to PyKit and read `"SCORE_HIGH"` directly in AdvantageScope instead of guessing what `state = 3` meant.

```python
from dataclasses import dataclass
from enum import Enum, auto


class RobotState(Enum):
    """All high-level poses the superstructure can command."""

    STOW = auto()
    INTAKE = auto()
    SCORE_LOW = auto()
    SCORE_HIGH = auto()


@dataclass(frozen=True)
class SuperstructureTarget:
    """Physical setpoints for each mechanism in a given state."""

    elevator_height_m: float
    wrist_angle_rad: float
    intake_volts: float = 0.0


STATE_TARGETS: dict[RobotState, SuperstructureTarget] = {
    RobotState.STOW: SuperstructureTarget(elevator_height_m=0.02, wrist_angle_rad=1.40),
    RobotState.INTAKE: SuperstructureTarget(
        elevator_height_m=0.10, wrist_angle_rad=-0.25, intake_volts=6.0
    ),
    RobotState.SCORE_LOW: SuperstructureTarget(elevator_height_m=0.45, wrist_angle_rad=0.35),
    RobotState.SCORE_HIGH: SuperstructureTarget(elevator_height_m=1.15, wrist_angle_rad=0.50),
}
```

---

## Bite 2: Waiting Safely with `WaitUntilCommand`

To keep the wrist from colliding with the bumper, we need a way to say:
> *"Command the elevator to move up, **pause this sequence until the elevator is physically above the bumper**, and only then pivot the wrist."*

`commands2.WaitUntilCommand(condition)` does exactly that. It takes a zero-argument function returning a `bool` (such as a `lambda`) and finishes on the first 20 ms loop where `condition()` returns `True`.

### The Golden Rule: Always Add `.with_timeout(...)`
What if the elevator motor trips a breaker or an encoder wire comes loose? Without a timeout, `WaitUntilCommand` would wait forever and lock up your entire state machine. Chaining `.with_timeout(seconds)` guarantees the command moves on (or aborts) instead of hanging during a match.

```python
import commands2

SAFE_ELEVATOR_CLEARANCE_M = 0.30
WRIST_TUCKED_ANGLE_RAD = 1.20


def safe_move_to_score_high(elevator, wrist, intake) -> commands2.Command:
    """Raise elevator clear of the bumper BEFORE pivoting the wrist."""
    target = STATE_TARGETS[RobotState.SCORE_HIGH]

    return (
        elevator.set_height_once(target.elevator_height_m)
        .and_then(
            commands2.WaitUntilCommand(
                lambda: elevator.get_height_m() >= SAFE_ELEVATOR_CLEARANCE_M
            ).with_timeout(1.5)
        )
        .and_then(wrist.set_angle_once(target.wrist_angle_rad))
        .and_then(intake.set_voltage_once(target.intake_volts))
    )
```

Notice the reverse order when returning to `STOW`:
1. Tuck the **wrist** back inside the frame first,
2. `WaitUntilCommand(lambda: wrist.get_angle_rad() >= WRIST_TUCKED_ANGLE_RAD).with_timeout(1.0)`,
3. Lower the **elevator** down to `STOW`.

---

## Bite 3: Dispatching States with `SelectCommand`

Once you have safe transition commands for each `RobotState`, how do you pick the right one dynamically at runtime?

`commands2.SelectCommand(commands, selector)` takes:
1. `commands`: A `dict` mapping each `Enum` key to a `Command`, and
2. `selector`: A callable (like `lambda: self.desired_state`) that returns the key to run when the `SelectCommand` is scheduled.

```python
import commands2
from pykit.logger import Logger


class Superstructure:
    """Coordinates Elevator, Wrist, and Intake without mechanism collisions."""

    def __init__(self, elevator, wrist, intake) -> None:
        self.elevator = elevator
        self.wrist = wrist
        self.intake = intake
        self.desired_state = RobotState.STOW
        self.current_state = RobotState.STOW

    def _build_transition(self, state: RobotState) -> commands2.Command:
        target = STATE_TARGETS[state]

        if state == RobotState.STOW:
            # Tuck wrist BEFORE lowering elevator into the bumper zone
            return (
                self.intake.set_voltage_once(0.0)
                .and_then(self.wrist.set_angle_once(target.wrist_angle_rad))
                .and_then(
                    commands2.WaitUntilCommand(
                        lambda: self.wrist.get_angle_rad() >= WRIST_TUCKED_ANGLE_RAD
                    ).with_timeout(1.0)
                )
                .and_then(self.elevator.set_height_once(target.elevator_height_m))
                .and_then(commands2.cmd.run_once(lambda: self._mark_arrived(state)))
            )

        # For extended states, raise elevator to safe clearance BEFORE pivoting wrist
        return (
            self.elevator.set_height_once(target.elevator_height_m)
            .and_then(
                commands2.WaitUntilCommand(
                    lambda: self.elevator.get_height_m() >= SAFE_ELEVATOR_CLEARANCE_M
                ).with_timeout(1.5)
            )
            .and_then(self.wrist.set_angle_once(target.wrist_angle_rad))
            .and_then(self.intake.set_voltage_once(target.intake_volts))
            .and_then(commands2.cmd.run_once(lambda: self._mark_arrived(state)))
        )

    def _mark_arrived(self, state: RobotState) -> None:
        self.current_state = state
        # PyKit supports logging Enum values directly (no .name/.value conversion needed)
        Logger.record_output("Superstructure/CurrentState", self.current_state)

    def request_state(self, state: RobotState) -> commands2.Command:
        """Return a command that requests `state` and runs the safe transition."""

        def _set_desired() -> None:
            self.desired_state = state
            Logger.record_output("Superstructure/DesiredState", state)

        transition_map: dict[RobotState, commands2.Command] = {
            s: self._build_transition(s) for s in RobotState
        }

        return commands2.cmd.run_once(_set_desired).and_then(
            commands2.SelectCommand(transition_map, lambda: self.desired_state)
        )
```

> **Subsystem Requirements Tip:** Notice that `Superstructure` itself does **not** need to inherit from `commands2.Subsystem` if the individual commands inside `_build_transition` (`elevator.set_height_once(...)`, `wrist.set_angle_once(...)`, `intake.set_voltage_once(...)`) already require their own subsystems. Because the outer `SelectCommand` inherits the union of all inner subsystem requirements, scheduling a new `request_state(...)` command automatically interrupts any in-progress transition!

---

## Bite 4: Wiring It Up in `RobotContainer`

Because `Superstructure` owns all the collision rules, your `RobotContainer` button bindings become clean, readable one-liners:

```python
# In RobotContainer.configure_button_bindings()
self.driver_controller.a().on_true(
    self.superstructure.request_state(RobotState.STOW)
)
self.driver_controller.x().on_true(
    self.superstructure.request_state(RobotState.INTAKE)
)
self.driver_controller.y().on_true(
    self.superstructure.request_state(RobotState.SCORE_HIGH)
)
```

### What Happens If the Driver Changes Their Mind Mid-Transition?
Suppose the driver presses **Y** (`SCORE_HIGH`), and half a second later realizes they are out of position and presses **A** (`STOW`):
1. `CommandScheduler` cancels the `SCORE_HIGH` command group immediately.
2. The `STOW` command group starts.
3. Because `STOW` still checks `WaitUntilCommand(lambda: self.wrist.get_angle_rad() >= WRIST_TUCKED_ANGLE_RAD)` before lowering the elevator, the wrist is **still** guaranteed to clear the bumper even if the previous transition was interrupted halfway through!

---

## Common Pitfalls

- **Forgetting `.with_timeout(...)` on `WaitUntilCommand`:** A single sensor glitch will freeze the state machine for the rest of the match. Always bound every wait.
- **Re-using the same `Command` instance in two groups:** WPILib `commands2` forbids adding the exact same `Command` object to two different command groups. Build fresh commands per state entry (as shown in `_build_transition` above).
- **Mixing direct subsystem commands with `Superstructure`:** If a separate button directly commands `wrist.set_angle_once(...)` without going through `Superstructure`, it can bypass your collision checks. Keep coordinated mechanisms behind `Superstructure`.

---

## Official Documentation & Next Steps

- [WPILib Command-Based: SelectCommand](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html#selecting-commands)
- [RobotPy `commands2` API Reference](https://robotpy.readthedocs.io/projects/commands-v2/en/stable/)
- [Python Standard Library: `enum.Enum`](https://docs.python.org/3/library/enum.html)
- Previous: [Command Groups and Composition](commandgroups.md)

{{#authors lmaxwell24}}
