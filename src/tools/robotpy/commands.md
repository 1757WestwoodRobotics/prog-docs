# Commands

## Why Do We Need Commands?

If a `Subsystem` is a tool (like an intake or drivetrain), a **Command** is the recipe that tells the tool *when to start*, *what to do every 20 ms*, *when to stop*, and *how to clean up*.

Keeping recipes (`commands/`) separate from hardware (`subsystems/`) lets you reuse the same `IntakeSubsystem` in teleop buttons, autonomous sequences, and emergency eject actions without rewriting motor code.

## The Command Lifecycle (4 Methods)

```mermaid
graph TD
    Start[Button Pressed / Auto Step] --> A["initialize() - runs once"]
    A --> B{"is_finished()?"}
    B -->|False| C["execute() - runs every 20 ms"]
    C --> B
    B -->|True| D["end(interrupted=False)"]
    subgraph Interrupted by another command or button released
        C --> E["end(interrupted=True)"]
    end
```

1. **`initialize()`**: Setup before starting (e.g., record starting pose or reset a timer). Runs **once**.
2. **`execute()`**: Repeated work every 20 ms (e.g., feed joystick speeds to the drivetrain).
3. **`is_finished() -> bool`**: Checked after every `execute()`. Return `True` when the goal is reached; return `False` to keep running.
4. **`end(interrupted: bool)`**: Runs **once** when finished or canceled (`interrupted=True` if a button was released or another command needed the subsystem). **Always stop motors here!**

> **RobotPy 2027 Warning:** Every method uses **`snake_case`** (`is_finished`, `add_requirements`, `set_name`). If you accidentally write `def isFinished(self):`, Python will silently ignore it and your command will never finish!

---

## Bite 1: Your First Command (`RunIntake`)

Here is a complete command that spins an intake until a break-beam sensor detects a game piece—and stops the motor safely if the driver lets go early:

```python
from commands2 import Command
from subsystems.intake import IntakeSubsystem


class RunIntake(Command):
    def __init__(self, intake: IntakeSubsystem, volts: float) -> None:
        super().__init__()
        self.intake = intake
        self.volts = volts
        # Tell CommandScheduler this command owns `intake` while running
        self.add_requirements(self.intake)
        self.set_name(type(self).__name__)

    def initialize(self) -> None:
        print("Intake started")

    def execute(self) -> None:
        self.intake.run_volts(self.volts)

    def is_finished(self) -> bool:
        # Stop automatically as soon as the sensor sees a game piece
        return self.intake.has_game_piece()

    def end(self, interrupted: bool) -> None:
        # Runs whether finished normally OR canceled when button released!
        self.intake.run_volts(0.0)
```

**Why `self.add_requirements(self.intake)` matters:**
If `EjectIntake` is scheduled while `RunIntake` is still running, `CommandScheduler` checks requirements, sees they both require `self.intake`, calls `RunIntake.end(interrupted=True)`, and then starts `EjectIntake`. Two commands never fight over the motor.

---

## Bite 2: One-Line Commands (`commands2.cmd`)

You don't need a whole new class for simple actions! `commands2.cmd` builds commands in a couple of lines:

```python
import commands2.cmd as cmd

# Run intake for at most 2 seconds, and guarantee it stops when done
timed_intake = (
    cmd.run(lambda: intake.run_volts(6.0), intake)
    .with_timeout(2.0)
    .finally_do(lambda _interrupted: intake.run_volts(0.0))
    .with_name("Timed Intake")
)
```

---

## Bite 3: Team 1757 Drive Commands

### Example A: Driving a Fixed Distance (`DriveDistance`)

Notice how `initialize()` saves the starting field pose, `execute()` drives robot-relative, `is_finished()` checks traveled distance, and `end()` zeros the speed:

```python
from enum import Enum, auto

from commands2 import Command
from wpimath import Pose2d

from robotstate import RobotState
from subsystems.drive.drivesubsystem import DriveSubsystem


class DriveDistance(Command):
    class Axis(Enum):
        X = auto()
        Y = auto()

    def __init__(
        self, distance: float, speed: float, axis: Axis, drive: DriveSubsystem
    ) -> None:
        super().__init__()
        self.distance = distance
        self.speed = speed
        self.axis = axis
        self.drive = drive
        self.start_pose = Pose2d()
        self.add_requirements(drive)

    def initialize(self) -> None:
        self.start_pose = RobotState.get_field_pose()

    def execute(self) -> None:
        vx = self.speed if self.axis == DriveDistance.Axis.X else 0.0
        vy = self.speed if self.axis == DriveDistance.Axis.Y else 0.0
        self.drive.arcade_drive_with_factors(
            vx, vy, 0.0, DriveSubsystem.CoordinateMode.RobotRelative
        )

    def is_finished(self) -> bool:
        displacement = (
            RobotState.get_field_pose().translation() - self.start_pose.translation()
        )
        traveled = abs(displacement.x) if self.axis == DriveDistance.Axis.X else abs(displacement.y)
        return traveled >= abs(self.distance)

    def end(self, interrupted: bool) -> None:
        self.drive.arcade_drive_with_factors(
            0.0, 0.0, 0.0, DriveSubsystem.CoordinateMode.RobotRelative
        )
```

### Example B: Teleop Field-Relative Drive (`AbsoluteRelativeDrive`)

Why does `AbsoluteRelativeDrive` accept `Callable[[], float]` functions instead of `float` numbers? Because controller stick positions change every 20 ms! Passing functions lets `execute()` read fresh values on every loop. And checking `MatchState.get_alliance() == Alliance.RED` flips controls automatically when driving from the Red driver station:

```python
from collections.abc import Callable
from math import atan2, pi

from commands2 import Command
from wpilib import Alliance, MatchState
from wpimath import PIDController, Rotation2d

from constants.trajectory import ROTATION_D_GAIN, ROTATION_I_GAIN, ROTATION_P_GAIN
from robotstate import RobotState
from subsystems.drive.drivesubsystem import DriveSubsystem
from util.angleoptimize import optimize_angle


class AbsoluteRelativeDrive(Command):
    def __init__(
        self,
        drive: DriveSubsystem,
        forward: Callable[[], float],
        sideways: Callable[[], float],
        rotation_x: Callable[[], float],
        rotation_y: Callable[[], float],
    ) -> None:
        super().__init__()
        self.drive = drive
        self.forward = forward
        self.sideways = sideways
        self.rotation_x = rotation_x
        self.rotation_y = rotation_y
        self.rotation_pid = PIDController(
            ROTATION_P_GAIN, ROTATION_I_GAIN, ROTATION_D_GAIN
        )
        self.add_requirements(self.drive)
        self.set_name(type(self).__name__)

    def rotation(self) -> float:
        rx, ry = self.rotation_x(), self.rotation_y()
        if rx == 0 and ry == 0:
            return 0.0

        target_rotation = atan2(rx, ry)
        if MatchState.get_alliance() == Alliance.RED:
            target_rotation += pi

        optimized = optimize_angle(
            RobotState.get_rotation(), Rotation2d(target_rotation)
        ).radians()
        return self.rotation_pid.calculate(RobotState.get_rotation().radians(), optimized)

    def execute(self) -> None:
        rotation = self.rotation()
        vx, vy = self.forward(), self.sideways()
        if abs(vx) < 0.01 and abs(vy) < 0.01 and abs(rotation) < 0.01:
            self.drive.defense_state()
            return

        sign = -1.0 if MatchState.get_alliance() == Alliance.RED else 1.0
        self.drive.arcade_drive_with_factors(
            sign * vx, sign * vy, rotation, DriveSubsystem.CoordinateMode.FieldRelative
        )
```

## Official Documentation

- [WPILib Commands Guide](https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html)
- [WPILib Command Scheduler](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html)
- [RobotPy `commands2` API](https://robotpy.readthedocs.io/en/stable/commands2/index.html)

{{#authors lmaxwell24}}
