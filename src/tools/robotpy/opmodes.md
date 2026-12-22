# OpModes & `CommandOpMode`

In WPILib 2027, **OpModes** (`wpilib.OpMode`) are the standard way to organize autonomous routines, teleoperated driving, and pit/diagnostic utilities—replacing the old `SendableChooser` + `TimedRobot` pattern.

---

## Why 2027 Replaces `SendableChooser` with OpModes

In RobotPy 2026 and earlier, teams had to:
1. Build a `SendableChooser` in Python and push it to `SmartDashboard`.
2. Inherit from `TimedRobot` and manually wire `autonomous_init()`, `teleop_init()`, and `test_init()` to read the chooser and cancel old commands.

In **WPILib 2027**, `SmartDashboard` and `SendableChooser` are **removed**. Instead, every autonomous routine, teleop mode, and utility mode is its own `OpMode` class:

- **Native Driver Station selection:** The Driver Station lists every registered OpMode directly (grouped by mode and category)—no dashboard chooser widget required.
- **Clean lifecycle isolation:** Each OpMode has its own `start()`, `periodic()`, and `end()` methods, so setup and cleanup live right next to the mode they belong to.
- **Works seamlessly with PyKit:** `LoggedOpModeRobot` wraps every OpMode cycle in `Logger.periodic_before_user()` and `Logger.periodic_after_user()` for deterministic nanosecond logging and replay.

```mermaid
flowchart TD
    Init["OpMode Selected: __init__(robot)"] --> Start["Robot Enabled: start()"]
    Start --> Periodic["Every 20 ms: periodic()"]
    Periodic -->|Still Enabled| Periodic
    Periodic -->|Disabled or Switched| End["Cleanup: end()"]
```

---

## Bite 1: `@autonomous`, `@teleop`, and `@utility` with `LoggedOpModeRobot`

WPILib 2027 provides three class decorators in `wpilib.opmodes`:

| Decorator | Robot Mode | Typical Use |
| :--- | :--- | :--- |
| `@autonomous` | Autonomous | Match auto routines (`DoNothingOpMode`, PathPlanner autos) |
| `@teleop` | Teleoperated | Normal driver-controlled teleop (`TeleopOpMode`) |
| `@utility` | Test / Utility | Pit checks, zeroing, or command-canceling diagnostic modes |

Each decorator accepts optional metadata:
- `name`: Display name on the Driver Station (defaults to the class name if omitted).
- `group`: Category label used to group related OpModes (e.g. `"Autonomous"`, `"Drive"`, `"Diagnostic"`).
- `description`: Short human-readable summary shown in the Driver Station.
- `text_color` / `background_color`: Optional `wpiutil.Color` styling.

### How Auto-Discovery Works

When your main robot class inherits from `LoggedOpModeRobot` (`pykit.loggedopmoderobot`):

```python
from pykit.loggedopmoderobot import LoggedOpModeRobot
import wpilib


class Orion(LoggedOpModeRobot):
    def __init__(self) -> None:
        super().__init__()  # auto_discover=True by default
```

`LoggedOpModeRobot.__init__()` automatically scans the `opmodes/` package next to `robot.py` for classes decorated with `@autonomous`, `@teleop`, or `@utility`, registers their factories, and publishes them to the Driver Station. When the Driver Station selects an OpMode, WPILib tries `OpModeClass(robot)` first (passing your robot instance) and falls back to `OpModeClass()` if `__init__` takes no arguments.

> **Important WPILib 2027 Rules:**
> 1. Never apply more than one OpMode decorator to the same class.
> 2. Never subclass a class that already has `@autonomous`, `@teleop`, or `@utility`—WPILib's discovery check will report an error. Put shared logic in a non-decorated base class (like `CommandOpMode`).

### Example: `@teleop` and `@utility` OpModes

```python
from typing import TYPE_CHECKING

from commands2.commandscheduler import CommandScheduler
import wpilib
from wpilib.opmodes import teleop, utility

from util import elasticlib

if TYPE_CHECKING:
    from robot import Orion


@teleop(
    name="Teleop",
    group="Drive",
    description="Teleoperated driving with driver controller bindings.",
)
class TeleopOpMode(wpilib.OpMode):
    """Teleoperated mode delegating driving to DriveSubsystem's default command."""

    def __init__(self, _robot: "Orion") -> None:
        super().__init__()

    def start(self) -> None:
        elasticlib.select_tab("Teleoperated")


@utility(
    name="Utility",
    group="Diagnostic",
    description="Diagnostic utility mode with active commands canceled.",
)
class UtilityOpMode(wpilib.OpMode):
    """Utility/test mode clearing scheduled commands on entry."""

    def __init__(self, _robot: "Orion") -> None:
        super().__init__()

    def start(self) -> None:
        CommandScheduler.get_instance().cancel_all()
```

---

## Bite 2: Wrapping a `commands2.Command` with `CommandOpMode`

Most of Team 1757's robot actions—and all PathPlanner routines—are written as [`commands2.Command`](./commands.md) objects. Rather than rewriting every command into `start()` / `periodic()` / `end()` boilerplate, **`CommandOpMode`** adapts any `commands2.Command` to WPILib's `OpMode` lifecycle:

```python
import commands2
from commands2.commandscheduler import CommandScheduler
import wpilib
from wpimath import Pose2d

from robotstate import RobotState
from util import elasticlib


class CommandOpMode(wpilib.OpMode):
    """Adapts a `commands2.Command` to WPILib 2027's `OpMode` lifecycle."""

    counts_as_auto: bool = True

    def __init__(
        self,
        command: commands2.Command,
        *,
        tab: str | None = "Autonomous",
        starting_pose: Pose2d | None = None,
    ) -> None:
        super().__init__()
        self.command = command
        self._tab = tab
        if starting_pose is not None:
            RobotState.set_autonomous_starting_location(starting_pose)

    def start(self) -> None:
        """Schedule the OpMode command when enabled."""
        CommandScheduler.get_instance().schedule(self.command)
        if self._tab is not None:
            elasticlib.select_tab(self._tab)

    def end(self) -> None:
        """Cancel the OpMode command when disabled or switched away."""
        if CommandScheduler.get_instance().is_scheduled(self.command):
            self.command.cancel()
```

### How `CommandOpMode` Works Step by Step

1. **Before enable (`__init__`):** Stores the `command`, optionally switches Elastic to `"Autonomous"` on start, and seeds `RobotState` with the routine's `starting_pose` if provided.
2. **On enable (`start`):** Schedules `self.command` on `CommandScheduler.get_instance()` and selects the Elastic tab.
3. **Every 20 ms (`robot_periodic`):** Your robot's `robot_periodic()` calls `CommandScheduler.get_instance().run()`, which executes the scheduled command alongside your subsystems.
4. **On disable or mode switch (`end`):** If `self.command` is still running, `CommandOpMode` cancels it cleanly so motors never stay spinning into teleop.

Notice that `CommandOpMode` is **not** decorated with `@autonomous`—that way concrete autonomous classes can safely inherit from it!

---

## Bite 3: `DoNothingOpMode`, `FallbackDriveForwardOpMode`, and Dynamic Autos

Even if PathPlanner files fail to deploy or haven't been created yet, our robot always registers two safe, command-based autonomous OpModes in `opmodes/auto.py`:

```python
from typing import TYPE_CHECKING

import commands2
import commands2.cmd as Commands
from wpilib.opmodes import autonomous

from constants.field import AUTO_DURATION
from opmodes.command_opmode import CommandOpMode
from subsystems.drive.drivesubsystem import DriveSubsystem

if TYPE_CHECKING:
    from robot import Orion


@autonomous(
    name="Do Nothing",
    group="Autonomous",
    description="Waits for the duration of autonomous without driving.",
)
class DoNothingOpMode(CommandOpMode):
    """No-op autonomous OpMode that keeps the robot idle."""

    counts_as_auto = False

    def __init__(self, _robot: "Orion") -> None:
        super().__init__(commands2.WaitCommand(AUTO_DURATION))


@autonomous(
    name="Fallback Drive Forward",
    group="Autonomous",
    description="Drives robot-relative forward at 25% for 2 seconds.",
)
class FallbackDriveForwardOpMode(CommandOpMode):
    """Simple open-loop drive-forward autonomous OpMode."""

    def __init__(self, robot: "Orion") -> None:
        drive = robot.container.drive
        command = (
            Commands.run(
                lambda: drive.arcade_drive_with_factors(
                    0.25,
                    0.0,
                    0.0,
                    DriveSubsystem.CoordinateMode.RobotRelative,
                ),
                drive,
            )
            .with_timeout(2.0)
            .finally_do(
                lambda _interrupted: drive.arcade_drive_with_factors(
                    0.0,
                    0.0,
                    0.0,
                    DriveSubsystem.CoordinateMode.RobotRelative,
                )
            )
            .with_name("Fallback Drive Forward")
        )
        super().__init__(command)
```

- **`DoNothingOpMode`**: Sets `counts_as_auto = False` so the robot's pre-match `wpiutil.Alert` still warns the drive team that no scoring auto is selected, while safely running a `WaitCommand` if enabled.
- **`FallbackDriveForwardOpMode`**: Guarantees a working "leave the starting zone" auto at any competition, using `.with_timeout(2.0)` and `.finally_do(...)` to zero the drivetrain when finished or interrupted.

### Registering PathPlanner Autos Dynamically

You can also register OpModes at runtime without decorators—for example, scanning `deploy/pathplanner/autos/*.auto` and calling `robot.add_opmode_factory(...)` followed by `self.publish_opmodes()`:

```python
robot.add_opmode_factory(
    hal.RobotMode.AUTONOMOUS,
    name,
    "PathPlanner",
    f"PathPlanner autonomous routine: {name}",
    partial(_make_pathplanner_opmode, name),
)
```

See [PathPlanner](./pp.md) for how `.auto` routines and starting poses are loaded.

---

## Bite 4: How the Driver Station Selects OpModes

1. **Publishing:** After `LoggedOpModeRobot` discovers decorated OpModes (and `Orion` registers any dynamic PathPlanner autos), `self.publish_opmodes()` sends the full list over NetworkTables to the WPILib Driver Station.
2. **Selecting:** The drive team picks an Autonomous, Teleop, or Utility OpMode directly in the Driver Station UI—grouped under `"Autonomous"`, `"PathPlanner"`, `"Drive"`, or `"Diagnostic"`.
3. **Listening in Robot Code:** `Orion` registers select and close listeners so `RobotContainer` knows whether a real auto (`counts_as_auto == True`) is active:

```python
def _init_opmodes(self) -> None:
    register_pathplanner_autos(self)
    self.publish_opmodes()

    def on_select(_name: str, opmode: wpilib.OpMode) -> None:
        self.selected_opmode = opmode
        self.container.auto_selected = bool(
            getattr(opmode, "counts_as_auto", False)
        )

    def on_close(_name: str, opmode: wpilib.OpMode) -> None:
        if self.selected_opmode is opmode:
            self.selected_opmode = None
            self.container.auto_selected = False

    self.add_opmode_select_listener(on_select)
    self.add_opmode_close_listener(on_close)
```

4. **Testing in Simulation:** In `pytest`, `wpilib.simulation.DriverStationSim.get_opmode_options()` returns every published OpMode's `name` and `id`, allowing automated tests to select `Do Nothing`, `Fallback Drive Forward`, or `Teleop` and verify command scheduling and cancellation.

---

## Official Documentation & Next Steps

- [RobotPy Documentation](https://robotpy.readthedocs.io/)
- [PyKit: Logging, Hardware IO & Deterministic Replay](./pykit.md)
- [Commands](./commands.md)
- [PathPlanner](./pp.md)
- [Elastic Dashboard](./elastic.md)
- [Testing and Simulation](./testing.md)

{{#authors lmaxwell24}}
