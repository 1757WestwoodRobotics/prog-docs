# PyKit: Logging, Hardware IO & Deterministic Replay

**PyKit** (`robotpy-pykit`) is Team 1757's Python port of FRC Team 6328's [AdvantageKit](https://docs.advantagekit.org/). It turns your robot into a **flight data recorder** that captures every sensor reading and driver input every 20 ms—and lets you **replay** an entire competition match offline on your laptop, even *after* you edit your code to fix a bug.

---

## Theory: How Deterministic Replay Works

Traditional robot logging records *outputs* (like `"Target Speed = 3.0 m/s"`). That tells you *what* the robot did, **not** why—and if you fix a bug in your Python math, you can't re-test it on Match 12 without going back to the field.

PyKit splits **everything** in a robot program into two strict categories:

1. **Inputs** — Every piece of information entering your Python code from the outside world:
   - Driver Station joysticks, match mode, and alliance color
   - Mechanism sensors (`*IOInputs`: encoder angles, currents, gyro yaw, camera observations)
   - Robot health (`SystemStats`, `PowerDistribution`, `Alert`s)
   - Live dashboard choices (`LoggedNetworkNumber`, `LoggedNetworkChooser`)
   - **The exact nanosecond cycle timestamp** (`RobotController.get_time()`)
2. **Outputs** — Everything your robot code *computes* from those inputs:
   - Motor commands, desired swerve states, estimated field pose (`Pose2d`), active commands

```mermaid
flowchart LR
    subgraph Cycle["Every 20 ms Robot Cycle"]
        A["Step 1: Logger.periodic_before_user()"] --> B["Step 2: Subsystem & Command Logic"]
        B --> C["Step 3: Logger.periodic_after_user()"]
    end

    Ext["Real / Sim Hardware + Joysticks"] -->|Live Mode| A
    LogIn["WPILOGReader (Match .wpilog)"] -->|Replay Mode: overwrites Inputs & Clock| A
    B -->|process_inputs & record_output| C
    C -->|Background ReceiverThread| Writer["WPILOGWriter (.wpilog)"]
    C -->|Background ReceiverThread| NT4["NT4Publisher (AdvantageScope / Elastic)"]
```

### Why This Makes Replay "Deterministic"
Your Python code is just a function: **`Outputs = f(Inputs)`**.

- **During a real match:** PyKit records every **Input** into `/RealInputs/...` and every **Output** into `/RealOutputs/...` inside a `.wpilog` file.
- **During replay on your laptop:** `WPILOGReader` feeds those exact saved **Inputs** (including the exact nanosecond timestamps!) back into your code.
  - If you run the **same** code, `/ReplayOutputs` matches `/RealOutputs` identically.
  - If you **fix a bug** in your subsystem or vision filter and replay the match log, `/ReplayOutputs` shows *exactly* what your fixed code would have commanded on the real field!

### Why Doesn't Logging Slow Down the 50 Hz Loop?
Writing files to a USB flash drive can briefly pause for several milliseconds. PyKit avoids stalling your drivetrain by copying the cycle's `LogTable` onto a background **`ReceiverThread`** queue (`queue.Queue(maxsize=2000)`). The main 50 Hz loop drops the snapshot in the queue and moves on immediately, while the background thread handles `.wpilog` disk writes and NT4 network publishing. *(In replay mode, the queue blocks so zero frames are ever dropped.)*

---

## Bite 1: Enabling PyKit in `robot.py`

Instead of inheriting from `wpilib.TimedRobot`, your robot inherits from **`LoggedRobot`** or **`LoggedOpModeRobot`**. That mixin automatically calls `Logger.periodic_before_user()`, runs your loop, and calls `Logger.periodic_after_user()`, plus drains the background logger cleanly on `Logger.end()` when the robot exits.

```python
import os
from commands2.commandscheduler import CommandScheduler
from pykit.loggedopmoderobot import LoggedOpModeRobot
from pykit.logger import Logger
from pykit.networktables.nt4publisher import NT4Publisher
from pykit.wpilog.wpilogreader import WPILOGReader
from pykit.wpilog.wpilogwriter import WPILOGWriter
import wpilib

from constants import ROBOT_MODE, RobotMode
from robotcontainer import RobotContainer


class Orion(LoggedOpModeRobot):
    def __init__(self) -> None:
        super().__init__()
        Logger.record_metadata("Robot", type(self).__name__)

        match ROBOT_MODE:
            case RobotMode.REAL:
                # Stream live over NT4 and record .wpilog to USB (/U/logs)
                Logger.add_data_receiver(NT4Publisher(True))
                Logger.add_data_receiver(WPILOGWriter())
            case RobotMode.SIMULATION:
                Logger.add_data_receiver(WPILOGWriter())
                Logger.add_data_receiver(NT4Publisher(True))
            case RobotMode.REPLAY:
                # Run as fast as CPU allows (no 20 ms real-time waiting)
                self.set_use_timing(False)
                log_path = os.path.abspath(os.environ["LOG_PATH"])
                Logger.set_replay_source(WPILOGReader(log_path))
                Logger.add_data_receiver(WPILOGWriter(log_path[:-7] + "_sim.wpilog"))

        Logger.start()
        self.container = RobotContainer()

    def robot_periodic(self) -> None:
        self.container.robot_periodic()
        CommandScheduler.get_instance().run()


if __name__ == "__main__":
    wpilib.RobotBase.main(Orion)
```

> **Note:** On the real robot (`RobotBase.is_real()`), `Logger.set_replay_source(...)` refuses to run as a safety guard so nobody can accidentally deploy replay mode to a competition field.

---

## Bite 2: The Hardware IO Boundary (`@autolog` + `process_inputs`)

PyKit only works if **every hardware sensor** enters through an `*IO` class rather than being read randomly inside commands or subsystems.

1. Define an `@autolog` dataclass inside your base `*IO` class.
2. Have the real hardware class (`*IOTalonFX`) fill that dataclass in `update_inputs(inputs)`.
3. Have the subsystem call `self.io.update_inputs(self.inputs)` followed by `Logger.process_inputs("Intake", self.inputs)`.

```python
from dataclasses import dataclass
from commands2 import Subsystem
from phoenix6 import BaseStatusSignal, CANBus
from phoenix6.controls import VoltageOut
from phoenix6.hardware.talon_fx import TalonFX
from pykit.autolog import autolog
from pykit.logger import Logger
import wpilib
from wpilib import CANPort


class IntakeIO:
    """Hardware boundary for the intake."""

    @autolog
    @dataclass
    class IntakeIOInputs:
        has_game_piece: bool = False
        applied_volts: float = 0.0
        velocity_rps: float = 0.0

    def update_inputs(self, inputs: IntakeIOInputs) -> None:
        """Populate `inputs` from sensors (blank in Replay mode)."""

    def set_voltage(self, volts: float) -> None:
        """Command the intake motor."""


class IntakeIOTalonFX(IntakeIO):
    """Real robot implementation using TalonFX + break-beam."""

    def __init__(self, can_id: int, beam_dio: int) -> None:
        self.motor = TalonFX(can_id, CANBus(CANPort.CAN_S0))
        self.beam = wpilib.DigitalInput(beam_dio)
        self.volts_req = VoltageOut(0)
        self.vel_sig = self.motor.get_velocity()
        self.volt_sig = self.motor.get_motor_voltage()

    def update_inputs(self, inputs: IntakeIO.IntakeIOInputs) -> None:
        BaseStatusSignal.refresh_all([self.vel_sig, self.volt_sig])
        inputs.has_game_piece = not self.beam.get()
        inputs.velocity_rps = self.vel_sig.value
        inputs.applied_volts = self.volt_sig.value

    def set_voltage(self, volts: float) -> None:
        self.motor.set_control(self.volts_req.with_output(volts))


class IntakeSubsystem(Subsystem):
    """Control logic only — runs identically on real robot, sim, and replay."""

    def __init__(self, io: IntakeIO) -> None:
        super().__init__()
        self.set_name(type(self).__name__)
        self.io = io
        self.inputs = IntakeIO.IntakeIOInputs()

    def periodic(self) -> None:
        self.io.update_inputs(self.inputs)
        # Live/Sim: writes `self.inputs` to log. Replay: overwrites `self.inputs` from log!
        Logger.process_inputs("Intake", self.inputs)
```

---

## Bite 3: Choosing the Right IO in `RobotContainer`

In `RobotContainer.__init__`, a `match ROBOT_MODE:` block picks real hardware, simulated hardware, or the blank base `IntakeIO()` for replay:

```python
from constants import ROBOT_MODE, RobotMode
from subsystems.intake import IntakeIO, IntakeIOTalonFX, IntakeSubsystem

match ROBOT_MODE:
    case RobotMode.REAL:
        intake_io: IntakeIO = IntakeIOTalonFX(15, 7)
    case RobotMode.SIMULATION:
        intake_io = IntakeIOSim()
    case _:
        # Replay: blank IO does nothing; Logger.process_inputs fills inputs from .wpilog!
        intake_io = IntakeIO()

self.intake = IntakeSubsystem(intake_io)
```

---

## Bite 4: Logging Outputs & Dashboard Inputs

### Recording Outputs
- **Imperative:** `Logger.record_output("Shooter/TargetRPS", target_rps)` anywhere in periodic/commands.
- **Declarative:** Decorate a class with `@autologgable_output` and methods/properties with `@autolog_output(key="...")` so PyKit samples and logs them automatically every cycle:

```python
from pykit.autolog import autolog_output, autologgable_output


@autologgable_output
class ShooterSubsystem(Subsystem):
    @autolog_output(key="Shooter/AtSpeed")
    def is_at_speed(self) -> bool:
        return abs(self.inputs.velocity_rps - self.target_rps) < 2.0
```

### Dashboard Inputs (`LoggedNetwork*` & `LoggedNetworkChooser`)
If an operator changes a number or auto choice on the dashboard during a match, raw `ntcore` subscribers wouldn't replay what they clicked. PyKit provides **`LoggedNetworkNumber`**, **`LoggedNetworkBoolean`**, **`LoggedNetworkString`**, and **`LoggedNetworkChooser`** (backed by WPILib 2027 `tunables.Selectable`):

```python
from pykit.networktables.loggednetworknumber import LoggedNetworkNumber

# Tunable number under /Tuning/ShooterSpeed (logged as an Input for replay!)
shooter_speed = LoggedNetworkNumber("/Tuning/ShooterSpeed", 50.0)
target_rps = shooter_speed.get()
```

---

## Bite 5: Running a Replay & Comparing Results

To replay a saved `.wpilog` from a match:

```bash
LOG_PATH=logs/match_12.wpilog uv run python src/robot.py sim
```

1. PyKit reads `match_12.wpilog` (checking that `/Timestamp` uses 2027 **nanoseconds**) and writes `match_12_sim.wpilog`.
2. Open `match_12_sim.wpilog` in [AdvantageScope](./ascope.md).
3. Compare `/RealOutputs/...` (what happened on the field) against `/ReplayOutputs/...` (what your current Python code produced).

---

## Golden Rules for PyKit Determinism

1. **Always use WPILib clocks, never Python's wall clock:** Use `wpilib.RobotController.get_time()` (nanoseconds) or `wpilib.Timer.get_timestamp()` (seconds)—**never** `time.time()` or `time.monotonic()` for control math, because PyKit only patches WPILib's clock during replay.
2. **Never bypass `*IO`:** Reading `wpilib.DigitalInput` or `TalonFX` directly inside a `Subsystem` or `Command` breaks replay because PyKit won't have a logged input for it.
3. **Always log units in SI (`meters`, `radians`, `volts`, `seconds`)** and prefer `WPIStruct` types (`Pose2d`, `Pose3d`, `SwerveModuleVelocity`) so AdvantageScope visualizes them directly.
4. **Call `Logger.end()` in `pytest` `finally:` blocks** so the background `ReceiverThread` drains cleanly and `wpiutil.set_now_impl(None)` restores the native clock.

## Official Documentation

- [AdvantageKit Documentation (Concepts, IO Interfaces & Replay)](https://docs.advantagekit.org/)
- [AdvantageScope Documentation](https://docs.advantagescope.org/)
- [Subsystems & Hardware IO](./subsystem.md)
- [Testing and Simulation](./testing.md)

{{#authors lmaxwell24}}
