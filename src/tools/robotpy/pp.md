# PathPlanner & Autonomous Pathing

## Why Not Just Drive Straight Using `WaitCommand`?

Beginner autonomous routines often say *"drive at 30% power for 2 seconds."* That breaks immediately at competition: a fresh battery drives farther than a low battery, and bumped wheels veer off-course with no way to recover.

**PathPlanner** solves this by letting you draw smooth field paths visually and using **`RobotState` pose feedback** (`Pose2d`) every 20 ms to steer the robot back onto the path automatically—plus mirror paths cleanly for Red vs. Blue alliance!

```mermaid
graph TD
    A[PathPlanner Desktop App] -->|Saves files in src/deploy/| B[Path & Auto Files]
    B -->|Loaded at Boot| C[Autonomous Command]
    C -->|CommandOpMode| D[Driver Station OpMode Selector]
    C -->|Target Velocities| E[DriveSubsystem]
    E -->|Odometry + Vision| F[RobotState Pose2d]
    F -->|Error Feedback| C
```

---

## Bite 1: Connecting `DriveSubsystem` to PathPlanner (`AutoBuilder`)

In `DriveSubsystem.__init__`, `AutoBuilder.configure(...)` gives PathPlanner four callbacks: how to read the robot's pose, how to reset pose, how fast the robot is moving, and how to command robot-relative `ChassisVelocities`—plus a Red-alliance supplier (`MatchState.get_alliance() == Alliance.RED`) so Blue paths mirror automatically.

> **2027 Packaging Note:** Early in a 2027 RobotPy release cycle, `robotpy-pathplannerlib` wheels may not be published yet. Guarding the import with `try/except ImportError` ensures your robot still boots and drives fallback autos without crashing!

```python
from wpilib import Alliance, MatchState
from wpimath import ChassisVelocities

try:
    from pathplannerlib.auto import AutoBuilder
    from pathplannerlib.controller import PPHolonomicDriveController
    from pathplannerlib.path import RobotConfig
except ImportError:
    AutoBuilder = None
    PPHolonomicDriveController = None
    RobotConfig = None

from constants.trajectory import PATH_FOLLOWING_ROTATION, PATH_FOLLOWING_TRANSLATION_AUTO
from robotstate import RobotState


class DriveSubsystem(Subsystem):
    def __init__(self) -> None:
        # ... module & IO setup ...
        if AutoBuilder is not None and PPHolonomicDriveController is not None and RobotConfig is not None:
            AutoBuilder.configure(
                RobotState.get_field_pose,
                RobotState.reset_pose,
                self.get_robot_relative_speeds,
                self.drive_path_planned,
                PPHolonomicDriveController(
                    PATH_FOLLOWING_TRANSLATION_AUTO,
                    PATH_FOLLOWING_ROTATION,
                ),
                RobotConfig.fromGUISettings(),
                lambda: MatchState.get_alliance() == Alliance.RED,
                self,
            )

    def drive_path_planned(self, chassis_speeds: ChassisVelocities, _feedforward) -> None:
        self.arcade_drive_with_speeds(
            chassis_speeds, DriveSubsystem.CoordinateMode.RobotRelative
        )
```

---

## Bite 2: Registering Autos as 2027 OpModes

In WPILib 2027 (`SendableChooser` removed), `src/opmodes/auto.py` scans `src/deploy/pathplanner/autos/` and registers each `.auto` file as a Driver Station autonomous OpMode using `CommandOpMode`:

```python
from functools import partial
import os
import hal
import wpilib
from pathplannerlib.auto import NamedCommands, PathPlannerAuto
from opmodes.command_opmode import CommandOpMode


def register_named_commands(intake) -> None:
    # Lets PathPlanner event markers trigger your subsystem commands by name
    NamedCommands.registerCommand("runIntake", RunIntake(intake, 6.0))


def _make_pathplanner_opmode(auto_name: str) -> CommandOpMode:
    return CommandOpMode(PathPlannerAuto(auto_name))


def register_pathplanner_autos(robot) -> None:
    autos_dir = os.path.join(wpilib.get_deploy_directory(), "pathplanner", "autos")
    if not os.path.isdir(autos_dir):
        return
    for filename in sorted(os.listdir(autos_dir)):
        name, ext = os.path.splitext(filename)
        if ext.lower() == ".auto":
            robot.add_opmode_factory(
                hal.RobotMode.AUTONOMOUS,
                name,
                "PathPlanner",
                f"PathPlanner autonomous routine: {name}",
                partial(_make_pathplanner_opmode, name),
            )
```

---

## Bite 3: Seeing Active Paths in AdvantageScope

Register `PathPlannerLogging` callbacks in `robot.py` so `PathPlanner/CurrentPose`, `TargetPose`, and `CurrentPath` show up directly on AdvantageScope's 2D Field view—making it obvious whether path errors come from odometry or PID tuning:

```python
from pathplannerlib.commands import PathPlannerLogging
from pykit.logger import Logger

PathPlannerLogging.setLogCurrentPoseCallback(
    lambda pose: Logger.record_output("PathPlanner/CurrentPose", pose)
)
PathPlannerLogging.setLogTargetPoseCallback(
    lambda pose: Logger.record_output("PathPlanner/TargetPose", pose)
)
PathPlannerLogging.setLogActivePathCallback(
    lambda poses: Logger.record_output("PathPlanner/CurrentPath", poses)
)
```

## Official Documentation

- [PathPlanner Documentation](https://pathplanner.dev/home.html)
- [WPILib OpModes & Autonomous Overview](https://docs.wpilib.org/)
- [Geometry & Coordinate Systems](./geo.md)

{{#authors lmaxwell24}}
