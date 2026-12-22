# Testing and Simulation

## Why Simulate and Test?

During build season, the physical robot is often on a mechanical table or electrical bench—meaning programmers don't always have hardware to test on. **Interactive simulation (`robotpy sim`)**, **PyKit log replay**, and **linters** let you verify your robot code on your laptop *before* match day.

> **Note on Unit Tests:** Team 1757 **rarely uses unit tests (`pytest`)** on competition robot code—interactive simulation and log replay usually catch real issues faster. Unit tests are something you *can* write (especially for tricky math or base infrastructure), but they are **not necessary** for day-to-day robot development.

```mermaid
graph LR
    A[Write Code] --> B[Run Interactive Sim]
    B --> C[Check with black / pylint / mypy]
    C --> D[Deploy to Robot]
    D --> E[Replay Match .wpilog]
```

---

## Bite 1: Running the Simulator

In RobotPy 2027, robot programs launch via `wpilib.RobotBase.main(...)` (replacing `wpilib.run()`):

```bash
# Start the RobotPy simulator GUI
uv run robotpy --main src/robot.py sim

# Or run robot.py directly
uv run python src/robot.py sim
```

Once the Sim GUI opens, drag **Driver Station** mode between `Disabled`, `Autonomous`, and `Teleoperated`, connect a laptop gamepad or keyboard joystick to port `0`, and watch your simulated robot drive in **AdvantageScope** or **Elastic** (`127.0.0.1`).

### How Virtual Driving Works (`SimulationManager`)
When no real motors are plugged in, Team 1757's `SimulationManager` (`src/simulation.py`) reads the speeds your code commanded, integrates `dx = vx * dt` every 20 ms to move a virtual `Pose2d` on a `Field2d`, and logs `Sim/RobotPose` to PyKit.

```python
from phoenix6.unmanaged import feed_enable
from pykit.logger import Logger
from wpilib import Field2d
from wpimath import Pose2d, Rotation2d, Transform2d


class SwerveDriveSim:
    def __init__(self, drive_subsystem) -> None:
        self.drive_subsystem = drive_subsystem
        self.pose = Pose2d()

    def update(self, dt: float) -> None:
        speeds = self.drive_subsystem.get_robot_relative_speeds()
        self.pose = self.pose + Transform2d(
            speeds.vx * dt, speeds.vy * dt, Rotation2d(speeds.omega * dt)
        )


class SimulationManager:
    def __init__(self, drive) -> None:
        self.drive_sim = SwerveDriveSim(drive)
        self.field = Field2d()

    def update(self, dt: float) -> None:
        # Phoenix 6 simulated motors stay disabled unless fed an enable heartbeat!
        feed_enable(dt)
        self.drive_sim.update(dt)
        self.field.set_robot_pose(self.drive_sim.pose)
        Logger.record_output("Sim/RobotPose", self.drive_sim.pose)
```

For WPILib sensors/motors without an `*IO` layer, `wpilib.simulation` provides classes like `PWMMotorControllerSim` and `QuadratureEncoderSim`, while Phoenix 6 exposes `.sim_state` directly on `TalonFX`, `CANcoder`, and `Pigeon2`.

---

## Bite 2 (Optional): Writing a Simple `pytest` Unit Test

Unit tests are **optional**—Team 1757 rarely uses them on robot code—but if you want an automated sanity check for math helpers or subsystem logic without opening the Sim GUI, `*IO` classes let you test `DriveSubsystem` with blank `DriveIO()` / `SwerveModuleIO()` objects:

```python
# src/tests/drive_test.py
import pytest
from wpimath import ChassisVelocities

from subsystems.drive.driveio import DriveIO
from subsystems.drive.drivesubsystem import DriveSubsystem
from subsystems.drive.swervemoduleio import SwerveModuleIO


def make_drive() -> DriveSubsystem:
    return DriveSubsystem(
        DriveIO(),
        (
            SwerveModuleIO("fl"),
            SwerveModuleIO("fr"),
            SwerveModuleIO("bl"),
            SwerveModuleIO("br"),
        ),
    )


def test_forward_drive_sets_all_wheels_forward() -> None:
    drive = make_drive()
    drive.arcade_drive_with_speeds(
        ChassisVelocities(1.0, 0.0, 0.0),
        DriveSubsystem.CoordinateMode.RobotRelative,
    )
    assert len(drive.expected_swerve_states) == 4
    assert all(
        s.velocity == pytest.approx(1.0, abs=0.05) for s in drive.expected_swerve_states
    )
```

---

## Bite 3 (Optional): Testing Auto -> Teleop Lifecycle (`DriverStationSim`)

If you are building core framework or OpMode infrastructure and want an automated lifecycle test, `DriverStationSim` lets a `pytest` test step `Orion` from Autonomous to Teleop in memory:

```python
import hal
from commands2.commandscheduler import CommandScheduler
from pykit.logger import Logger
from wpilib.simulation import DriverStationSim

from robot import Orion


def step_robot(bot: Orion, opmode_id: int, mode: hal.RobotMode, enabled: bool) -> None:
    DriverStationSim.set_opmode(opmode_id)
    DriverStationSim.set_robot_mode(mode)
    DriverStationSim.set_enabled(enabled)
    DriverStationSim.notify_new_data()
    Logger.periodic_before_user()
    bot._loop_func()
    Logger.periodic_after_user(1000, 100)


def test_auto_to_teleop_transition(tmp_path, monkeypatch) -> None:
    monkeypatch.chdir(tmp_path)
    hal.initialize()
    Logger.reset()
    CommandScheduler.get_instance().reset_instance()

    bot = Orion()
    try:
        options = {opt.name: opt.id for opt in DriverStationSim.get_opmode_options()}
        step_robot(bot, options["Fallback Drive Forward"], hal.RobotMode.AUTONOMOUS, True)
        assert any(abs(s.velocity) > 0.1 for s in bot.container.drive.expected_swerve_states)

        step_robot(bot, options["Teleop"], hal.RobotMode.TELEOPERATED, True)
        assert all(abs(s.velocity) < 1e-6 for s in bot.container.drive.expected_swerve_states)
    finally:
        # Always call Logger.end() so PyKit restores the native WPILib clock on teardown
        Logger.end()
        CommandScheduler.get_instance().reset_instance()
```

---

## Bite 4: Time-Travel Debugging (PyKit Log Replay)

Suppose something broke during an actual match and you saved the `.wpilog` file. With PyKit, you can fix a bug in your Python code and re-run that exact match offline:

```bash
LOG_PATH=logs/match_01.wpilog uv run python src/robot.py sim
```

1. `ROBOT_MODE` switches to `RobotMode.REPLAY`.
2. `WPILOGReader` feeds the exact recorded gyro, encoder, joystick, and camera inputs back into your updated `Subsystem`s.
3. PyKit writes a new `match_01_sim.wpilog` so you can compare before vs. after in [AdvantageScope](./ascope.md).

---

## Bite 5: Code Quality Checks Before Committing

Team 1757 primarily uses formatting, linting, and type checking to catch bugs before deploying—with `pytest` available if you wrote optional tests:

| Command | Why We Run It |
|---|---|
| `uv run black --check src` | Keeps formatting identical so Git diffs stay clean |
| `uv run pylint src` | Catches unused variables, bad imports, and style bugs |
| `uv run mypy src` | Catches mismatched types (e.g., passing a `float` where a `Pose2d` is expected) |
| `uv run pytest -v` *(optional)* | Runs any optional unit or lifecycle tests in `src/tests/` |

## Official Documentation

- [WPILib Robot Simulation Guide](https://docs.wpilib.org/en/stable/docs/software/wpilib-tools/robot-simulation/index.html)
- [AdvantageKit / PyKit Log Replay](https://docs.advantagekit.org/data-flow/replay-checks)
- [pytest Documentation](https://docs.pytest.org/)

{{#authors lmaxwell24}}
