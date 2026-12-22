# Robot File Structure

If you are coming from small single-file Python scripts, seeing 20+ files in a robot repository can feel intimidating. You don't need to understand every file on day one! Each folder exists to solve one specific problem so teammates can work on different parts of the robot without stepping on each other's code.

## Bite 1: The Bare-Minimum Robot Project

To understand why our codebase is organized the way it is, start with the four core pieces every command-based robot has:

```mermaid
graph TD
    A["robot.py (Main Loop)"] --> B["robotcontainer.py (Wiring Hub)"]
    B --> C["subsystems/ (Own the Hardware)"]
    B --> D["commands/ (Use the Subsystems)"]
    C --> E["constants/ (Numbers & IDs)"]
    D --> E
```

1. **`robot.py` (The Engine):** Starts the robot and runs the 50 Hz loop. You rarely edit this file once the season starts.
2. **`robotcontainer.py` (The Wiring Closet):** Creates your subsystems, sets default commands, and connects controller buttons to commands.
3. **`constants/` (The Settings Folder):** Stores motor CAN IDs, gear ratios, and speed limits in one place instead of hiding magic numbers inside logic.
4. **`subsystems/` & `commands/` (The Actual Behavior):** Subsystems control physical mechanisms (intake, elevator, drivetrain); commands tell subsystems *when* and *how* to move.

### Minimal `robot.py` Example

In RobotPy 2027, robot classes inherit from `LoggedRobot` (classic TimedRobot loop) or `LoggedOpModeRobot` (WPILib 2027 OpModes) and start with `wpilib.RobotBase.main(...)`:

```python
from commands2.commandscheduler import CommandScheduler
from pykit.loggedrobot import LoggedRobot
from pykit.logger import Logger
import wpilib

from robotcontainer import RobotContainer


class MyRobot(LoggedRobot):
    def __init__(self) -> None:
        super().__init__()
        Logger.start()
        self.container = RobotContainer()

    def robot_periodic(self) -> None:
        # Runs every 20 ms: executes active commands & subsystem periodic() methods
        CommandScheduler.get_instance().run()


if __name__ == "__main__":
    wpilib.RobotBase.main(MyRobot)
```

---

## Bite 2: Why Team 1757 Adds Two More Layers (`*IO` & `RobotState`)

When you open Team 1757's competition repository (`2027-BioCore`), you will notice extra files like `swervemoduleio.py`, `swervemoduleiotalonfx.py`, `robotstate.py`, and `opmodes/`. Here is **why** they exist:

- **Why `*IO` files (`subsystems/drive/driveio.py`, `driveiopigeon.py`)?**
  If motor calls are mixed directly into your subsystem math, you cannot run that code without real hardware plugged in. Putting hardware calls behind an `*IO` class lets **PyKit** record every sensor input during a match and **replay** that exact match on your laptop later—or swap in a simulator (`*IOSim`) with one `if/match` statement in `RobotContainer`. *(You will learn this step-by-step in [Subsystems](./subsystem.md).)*
- **Why `operatorinterface.py`?**
  Keeps Xbox stick deadbands, inversions, and button ports out of `robotcontainer.py` so controller layouts are easy to change between drivers.
- **Why `opmodes/`?**
  WPILib 2027 lets you define `@autonomous`, `@teleop`, and `@utility` modes cleanly in separate files instead of stuffing everything into `SendableChooser`.
- **Why `simulation.py` & `tests/`?**
  Lets you simulate driving on a virtual field before deploying to the robot (plus an optional `tests/` folder if you ever choose to write `pytest` checks).

---

## Bite 3: Full Team 1757 (`2027-BioCore`) Folder Map

Once you know the role of each piece, the full repository layout is much easier to navigate:

```
project-root/
├── pyproject.toml                  # uv / RobotPy packages, pytest, black, pylint, mypy
├── src/
│   ├── robot.py                    # Entry point: LoggedOpModeRobot / LoggedRobot
│   ├── robotcontainer.py           # Wires subsystems, IO mode, alerts, button bindings
│   ├── robotstate.py               # Shared robot field pose (odometry + vision fusion)
│   ├── operatorinterface.py        # Controller wrappers & joystick shaping
│   ├── simulation.py               # Virtual drivetrain & field simulation
│   ├── opmodes/                    # @autonomous, @teleop, @utility modes (2027)
│   │   ├── command_opmode.py       # Runs a commands2.Command inside an OpMode
│   │   ├── auto.py                 # Autonomous OpModes & PathPlanner registration
│   │   └── teleop.py               # Teleop & diagnostic OpModes
│   ├── constants/                  # ALL_CAPS settings grouped by topic
│   │   ├── __init__.py             # Timing, CAN buses, RobotMode (REAL/SIMULATION/REPLAY)
│   │   ├── drive.py                # Dimensions, gearing, PIDGains, SwerveModuleConfig
│   │   ├── oi.py                   # Controller deadbands & rumble
│   │   └── vision.py               # Camera transforms & AprilTag settings
│   ├── subsystems/                 # Hardware abstraction (Subsystem + *IO + *IOSim)
│   │   ├── drive/
│   │   └── vision/
│   ├── commands/                   # Reusable actions (AbsoluteRelativeDrive, ResetGyro...)
│   ├── util/                       # Team helpers (elasticlib, alertutil, phoenixutil...)
│   ├── deploy/                     # PathPlanner files copied onto the robot
│   └── tests/                      # Optional pytest checks (rarely needed)
```

### Real vs. Sim vs. Replay in `robot.py`

When `robot.py` boots, it checks `ROBOT_MODE` (from `constants/__init__.py`) to decide where PyKit should read inputs from and write logs to:

```python
import os
from pykit.loggedopmoderobot import LoggedOpModeRobot
from pykit.logger import Logger
from pykit.networktables.nt4publisher import NT4Publisher
from pykit.wpilog.wpilogreader import WPILOGReader
from pykit.wpilog.wpilogwriter import WPILOGWriter
import wpilib

from constants import ROBOT_MODE, RobotMode


class Orion(LoggedOpModeRobot):
    def __init__(self) -> None:
        super().__init__()
        Logger.record_metadata("Robot", type(self).__name__)

        match ROBOT_MODE:
            case RobotMode.REAL:
                Logger.add_data_receiver(NT4Publisher(True))
                Logger.add_data_receiver(WPILOGWriter())
            case RobotMode.SIMULATION:
                Logger.add_data_receiver(WPILOGWriter())
                Logger.add_data_receiver(NT4Publisher(True))
            case RobotMode.REPLAY:
                self.set_use_timing(False)  # Run as fast as CPU allows
                log_path = os.path.abspath(os.environ["LOG_PATH"])
                Logger.set_replay_source(WPILOGReader(log_path))
                Logger.add_data_receiver(WPILOGWriter(log_path[:-7] + "_sim.wpilog"))

        Logger.start()
```

## Official Documentation

- [WPILib Command-Based Project Structure](https://docs.wpilib.org/en/stable/docs/software/commandbased/structuring-command-based-project.html)
- [RobotPy `wpilib` Reference](https://robotpy.readthedocs.io/en/stable/wpilib/index.html)
- [AdvantageKit / PyKit Architecture](https://docs.advantagekit.org/)

{{#authors lmaxwell24}}
