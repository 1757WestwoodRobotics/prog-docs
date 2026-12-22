# Command Groups and Composition

## Why Compose Commands?

Imagine autonomous mode needs your robot to:
1. Reset its starting pose,
2. Drive forward *while* spinning up the intake, and
3. Stop driving after 2 seconds even if the intake sensor hasn't triggered yet.

Instead of writing one giant, fragile 150-line `AutoCommand` class, **Command Groups** let you snap small, tested commands together like LEGO bricks.

```mermaid
graph TD
    A[Command Groups] --> B[Sequential - One after another]
    A --> C[Parallel - Together until ALL finish]
    A --> D[ParallelRace - Together until FIRST finishes]
    A --> E[ParallelDeadline - Together until DEADLINE finishes]

    style A fill:#e1f5fe
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#fce4ec
    style E fill:#f3e5f5
```

> **One Golden Rule (Subsystem Conflicts):** Two commands running *at the same time* inside a parallel group **cannot** require the same subsystem (e.g., two drive commands can't run in parallel, though `Drive` + `Intake` can!).

---

## Bite 1: The 4 Ways to Combine Commands

### 1. Sequential (`SequentialCommandGroup` or `.and_then(...)`)
Runs step 1 to completion, then step 2, then step 3:

```python
import commands2
from wpimath import Pose2d

from commands.drivedistance import DriveDistance
from commands.resetdrive import ResetDrive


class DriveAndScoreAuto(commands2.SequentialCommandGroup):
    def __init__(self, drive, shooter) -> None:
        super().__init__(
            ResetDrive(drive, Pose2d(0, 0, 0)),
            DriveDistance(1.5, 0.4, DriveDistance.Axis.X, drive),
            ShootGamePiece(shooter),
        )
        self.set_name("DriveAndScoreAuto")
```

### 2. Parallel (`ParallelCommandGroup` or `.along_with(...)`)
Runs commands at the same time and finishes once **every** command finishes:

```python
prep_shot = commands2.ParallelCommandGroup(
    MoveArmToAngle(arm, 0.8),
    SpinUpShooter(shooter, 60.0),
)
```

### 3. Parallel Race (`ParallelRaceGroup`, `.race_with(...)`, or `.with_timeout(...)`)
Runs commands at the same time and **cancels the rest as soon as the first one finishes**.

**Why is this one of the most important safety patterns in FRC?**
Suppose `RunIntake` waits for a break-beam sensor to see a game piece—but during a match the sensor wire gets unplugged or you miss the game piece! Without a timeout race, autonomous would sit stuck forever. Racing against `WaitCommand(2.5)` guarantees the sequence moves on:

```python
safe_intake = commands2.ParallelRaceGroup(
    RunIntake(intake, 6.0),
    commands2.WaitCommand(2.5),  # Maximum 2.5 seconds
)
```

### 4. Parallel Deadline (`ParallelDeadlineGroup` or `.deadline_for(...)`)
Runs commands together and cancels all helper commands as soon as the **deadline** (main) command finishes:

```python
drive_while_intaking = commands2.ParallelDeadlineGroup(
    DriveDistance(2.0, 0.5, DriveDistance.Axis.X, drive),  # Deadline (main task)
    RunIntake(intake, 6.0),                                # Stops when driving finishes
)
```

---

## Bite 2: Fluent Decorators (`snake_case` in 2027)

Instead of nesting lots of `SequentialCommandGroup(...)` classes, every `commands2.Command` has readable chainable methods:

```python
from wpimath import Pose2d

# Run A -> then B (capped at 2s) -> then rumble for 0.5s
sequence = (
    ResetDrive(drive, Pose2d())
    .and_then(DriveDistance(1.5, 0.4, DriveDistance.Axis.X, drive).with_timeout(2.0))
    .and_then(oi.rumble_controllers_command().with_timeout(0.5))
)

# Run intake while driving, stopping intake when drive finishes:
intake_leg = DriveDistance(2.0, 0.4, DriveDistance.Axis.X, drive).deadline_for(
    RunIntake(intake, 6.0)
)

# Repeat a command forever until interrupted, or stop when a sensor triggers:
flash_leds = BlinkLED(leds).repeatedly()
intake_until_loaded = RunIntake(intake, 6.0).until(intake.has_game_piece)
```

Useful decorators to know:
- `.with_timeout(seconds)` — adds a max time limit (`ParallelRaceGroup` with `WaitCommand`).
- `.only_if(condition)` / `.unless(condition)` — skips the command if a condition isn't met at start.
- `.before_starting(fn, [reqs])` / `.finally_do(fn)` — quick setup or cleanup without subclassing.
- `.with_name("StepName")` — shows a clear label in AdvantageScope.

---

## Bite 3: Choosing Commands at Runtime (`ConditionalCommand` & `SelectCommand`)

When a decision depends on live sensor state *when the command runs* (not when the robot boots):

```python
from enum import Enum, auto
import commands2


class Level(Enum):
    LOW = auto()
    HIGH = auto()


# Two-way branch:
align_or_fallback = commands2.ConditionalCommand(
    DriveToVisionTarget(drive, vision),
    DriveDistance(1.5, 0.4, DriveDistance.Axis.X, drive),
    vision.has_target,
)

# Multi-way branch:
score_at_level = commands2.SelectCommand(
    {
        Level.LOW: MoveElevator(elevator, 0.3),
        Level.HIGH: MoveElevator(elevator, 1.2),
    },
    operator_state.get_selected_level,
)
```

> **Why not a normal Python `if/else` in `__init__`?**
> An `if` inside `__init__` runs **once when the robot turns on**—it will never re-check `vision.has_target()` during the match! `ConditionalCommand`, `SelectCommand`, and `DeferredCommand` wait until the command is actually scheduled to check the condition.

## Logging Active Commands with PyKit

In `robot.py`, Team 1757 hooks `CommandScheduler` so AdvantageScope shows a live timeline of every running command under `Commands/<Name>`:

```python
from commands2.commandscheduler import CommandScheduler
from pykit.logger import Logger

scheduler = CommandScheduler.get_instance()
counts: dict[str, int] = {}


def log_cmd(command: commands2.Command, active: bool) -> None:
    name = command.get_name()
    counts[name] = counts.get(name, 0) + (1 if active else -1)
    Logger.record_output(f"Commands/{name}", counts[name] > 0)


scheduler.on_command_initialize(lambda c: log_cmd(c, True))
scheduler.on_command_finish(lambda c: log_cmd(c, False))
scheduler.on_command_interrupt(lambda c: log_cmd(c, False))
```

## Official Documentation

- [WPILib Command Compositions](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html)
- [WPILib `commands2.cmd` Factories](https://robotpy.readthedocs.io/en/stable/commands2/cmd.html)

{{#authors lmaxwell24}}
