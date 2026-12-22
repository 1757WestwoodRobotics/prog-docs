# RobotPy 2027 Practice Challenges

## Why Practice Without a Real Robot?

Reading documentation teaches you *what* a method does, but muscle memory comes from writing a subsystem, wiring a command, and watching it actually move in simulation.

Every challenge below runs **on your laptop** using WPILib's simulator (`uv run robotpy --main src/robot.py sim`) and PyKit + AdvantageScope—no roboRIO or physical motors required!

**Before you start:**
- Make sure your project uses RobotPy 2027 (`uv sync` with `pyproject.toml`).
- Launch the simulator anytime with:
  ```bash
  uv run robotpy --main src/robot.py sim
  ```
- Review [Subsystems](subsystem.md), [Commands](commands.md), [From Controller to Action](controls.md), and [PyKit](pykit.md) if you get stuck.

---

## Challenge 1: 1-Motor `IntakeSubsystem` + `IntakeIO` + Current Limit

### Goal
Build a single-motor intake using PyKit's **Hardware IO pattern** so your subsystem logic works identically on a real `TalonFX` and in laptop simulation, while protecting the motor from burning out with a supply current limit.

### Requirements
1. **Bite 1 — `IntakeIO` (`subsystems/intake/intakeio.py`):**
   - Create an `@autolog` `@dataclass` named `IntakeIOInputs` with `applied_volts: float = 0.0` and `supply_current_amps: float = 0.0`.
   - Define `IntakeIO` with `update_inputs(self, inputs: IntakeIOInputs) -> None` and `set_voltage(self, volts: float) -> None`.
2. **Bite 2 — `IntakeIOTalonFX` (`subsystems/intake/intakeiotalonfx.py`):**
   - Create a `TalonFX` on `CANBus(CANPort.CAN_S0)`.
   - Apply a `TalonFXConfiguration` with `CurrentLimitsConfigs` (`supply_current_limit = 40.0`, `supply_current_limit_enable = True`).
   - Read motor voltage and supply current in `update_inputs()`.
3. **Bite 3 — `IntakeIOSim` + `IntakeSubsystem`:**
   - Implement a simple `IntakeIOSim` (using `wpimath.DCMotor` + `FlywheelSim` or a simple stored voltage) so `uv run robotpy --main src/robot.py sim` logs realistic values.
   - In `IntakeSubsystem.periodic()`, call `self.io.update_inputs(self.inputs)` and `Logger.process_inputs("Intake", self.inputs)`.

### How to Test in `uv run robotpy --main src/robot.py sim`
1. Instantiate `IntakeSubsystem(IntakeIOSim())` inside `RobotContainer`.
2. Run `uv run robotpy --main src/robot.py sim`, open AdvantageScope (or the Sim GUI NetworkTables viewer), and verify `/RealOutputs/Intake` or `/Intake/applied_volts` updates when `run_volts(6.0)` is called.

<details>
<summary>Solution</summary>

```python
# subsystems/intake/intakeio.py
from dataclasses import dataclass
from pykit.autolog import autolog


class IntakeIO:
    """Hardware abstraction for a 1-motor intake."""

    @autolog
    @dataclass
    class IntakeIOInputs:
        applied_volts: float = 0.0
        supply_current_amps: float = 0.0

    def update_inputs(self, inputs: IntakeIOInputs) -> None:
        pass

    def set_voltage(self, volts: float) -> None:
        pass
```

```python
# subsystems/intake/intakeiotalonfx.py
from phoenix6 import CANBus
from phoenix6.configs import CurrentLimitsConfigs, TalonFXConfiguration
from phoenix6.controls import VoltageOut
from phoenix6.hardware.talon_fx import TalonFX
from wpilib import CANPort

from subsystems.intake.intakeio import IntakeIO


class IntakeIOTalonFX(IntakeIO):
    """Real TalonFX implementation with a 40 A supply current limit."""

    def __init__(self, can_id: int = 15) -> None:
        self.motor = TalonFX(can_id, CANBus(CANPort.CAN_S0))
        self.voltage_req = VoltageOut(0.0)

        config = TalonFXConfiguration()
        config.current_limits = (
            CurrentLimitsConfigs()
            .with_supply_current_limit(40.0)
            .with_supply_current_limit_enable(True)
        )
        self.motor.configurator.apply(config)

    def update_inputs(self, inputs: IntakeIO.IntakeIOInputs) -> None:
        inputs.applied_volts = self.motor.get_motor_voltage().value
        inputs.supply_current_amps = self.motor.get_supply_current().value

    def set_voltage(self, volts: float) -> None:
        self.motor.set_control(self.voltage_req.with_output(volts))
```

```python
# subsystems/intake/intakeiosim.py
from subsystems.intake.intakeio import IntakeIO


class IntakeIOSim(IntakeIO):
    """Lightweight simulation plug for testing in `uv run robotpy --main src/robot.py sim`."""

    def __init__(self) -> None:
        self._volts = 0.0

    def update_inputs(self, inputs: IntakeIO.IntakeIOInputs) -> None:
        inputs.applied_volts = self._volts
        # Approximate stall-free current draw proportional to applied voltage
        inputs.supply_current_amps = abs(self._volts) * 2.5

    def set_voltage(self, volts: float) -> None:
        self._volts = max(-12.0, min(12.0, volts))
```

```python
# subsystems/intake/intakesubsystem.py
from commands2 import Subsystem
from pykit.logger import Logger

from subsystems.intake.intakeio import IntakeIO


class IntakeSubsystem(Subsystem):
    def __init__(self, io: IntakeIO) -> None:
        super().__init__()
        self.set_name(type(self).__name__)
        self.io = io
        self.inputs = IntakeIO.IntakeIOInputs()

    def periodic(self) -> None:
        self.io.update_inputs(self.inputs)
        Logger.process_inputs("Intake", self.inputs)

    def run_volts(self, volts: float) -> None:
        self.io.set_voltage(volts)

    def stop(self) -> None:
        self.io.set_voltage(0.0)
```

</details>

---

## Challenge 2: `RunIntake` Command with `.with_timeout()` and `end(interrupted)` Cleanup

### Goal
Write a reusable `Command` that spins the intake while active, safely stops the motor in `end(interrupted)` whether it finishes normally or gets canceled, and pair it with `.with_timeout()` so it never runs forever in autonomous.

### Requirements
1. **Bite 1 — Command Class (`commands/runintake.py`):**
   - Subclass `commands2.Command`.
   - Call `self.add_requirements(self.intake)` and `self.set_name(type(self).__name__)` in `__init__`.
2. **Bite 2 — Lifecycle (`snake_case`):**
   - `execute()` commands `self.intake.run_volts(self.volts)`.
   - `is_finished()` returns `False` (runs until canceled or timed out).
   - `end(interrupted: bool)` **always** calls `self.intake.stop()` and logs `Logger.record_output("Intake/CommandInterrupted", interrupted)`.
3. **Bite 3 — Timeout Wrapper:**
   - Schedule `RunIntake(self.intake, 6.0).with_timeout(2.0)` so the motor automatically stops after `2.0` seconds.

### How to Test in `uv run robotpy --main src/robot.py sim`
1. Bind `RunIntake(self.intake, 6.0).with_timeout(2.0)` to a button or run it as an auto command.
2. Enable **Autonomous** (or **Teleop**) in the Sim GUI.
3. Watch `Intake/applied_volts` jump to `6.0` for 2 seconds, then drop back to `0.0` when `.with_timeout(2.0)` triggers `end(interrupted=True)`.

<details>
<summary>Solution</summary>

```python
# commands/runintake.py
from commands2 import Command
from pykit.logger import Logger

from subsystems.intake.intakesubsystem import IntakeSubsystem


class RunIntake(Command):
    def __init__(self, intake: IntakeSubsystem, volts: float = 6.0) -> None:
        super().__init__()
        self.intake = intake
        self.volts = volts
        self.add_requirements(self.intake)
        self.set_name(type(self).__name__)

    def initialize(self) -> None:
        Logger.record_output("Intake/Running", True)

    def execute(self) -> None:
        self.intake.run_volts(self.volts)

    def is_finished(self) -> bool:
        return False

    def end(self, interrupted: bool) -> None:
        # Always stop the motor whether finished normally or interrupted!
        self.intake.stop()
        Logger.record_output("Intake/Running", False)
        Logger.record_output("Intake/CommandInterrupted", interrupted)
```

```python
# Usage in RobotContainer (e.g., for Autonomous or a timed button press):
timed_intake_cmd = RunIntake(self.intake, 6.0).with_timeout(2.0)
```

</details>

---

## Challenge 3: `OperatorInterface` / `RobotContainer` Xbox `.while_true` / `.on_true` + Rumble

### Goal
Wire an Xbox controller using RobotPy 2027's `CommandXboxController` (`snake_case` trigger methods) so holding a button runs the intake, pressing another button pulses controller rumble as haptic feedback, and releasing stops everything cleanly.

### Requirements
1. **Bite 1 — Controller Wrapper (`operatorinterface.py`):**
   - Create `CommandXboxController(0)` inside an `OperatorInterface` class.
   - Expose trigger methods (`intake_trigger()`, `pulse_rumble_trigger()`) and a `set_rumble(amount: float)` helper using `wpilib.GenericHID.RumbleType.LEFT_RUMBLE` and `RIGHT_RUMBLE`.
2. **Bite 2 — `.while_true` Binding (`robotcontainer.py`):**
   - Bind `self.oi.intake_trigger().while_true(RunIntake(self.intake, 6.0))` so the intake spins only while the left bumper is held.
3. **Bite 3 — `.on_true` Rumble Feedback:**
   - Bind `self.oi.pulse_rumble_trigger().on_true(...)` using `commands2.cmd` (`cmd.run_end(...)` + `.with_timeout(0.25)`) so pressing `A` vibrates the controller for `0.25` seconds and automatically turns rumble off afterward.

### How to Test in `uv run robotpy --main src/robot.py sim`
1. In the Sim GUI, drag **Keyboard 0** (or a connected Xbox controller) into **Joystick[0]**.
2. Switch Robot State to **Teleoperated**.
3. Hold the Left Bumper key and watch `Intake/applied_volts` go to `6.0`, then return to `0.0` on release.
4. Press the `A` button key and verify in the Sim GUI Joystick panel (or physical controller) that rumble activates for `0.25` seconds and resets to `0.0`.

<details>
<summary>Solution</summary>

```python
# operatorinterface.py
from commands2.button import CommandXboxController, Trigger
from wpilib import GenericHID


class OperatorInterface:
    def __init__(self, port: int = 0) -> None:
        self.driver = CommandXboxController(port)

    def intake_trigger(self) -> Trigger:
        return self.driver.left_bumper()

    def pulse_rumble_trigger(self) -> Trigger:
        return self.driver.a()

    def set_rumble(self, amount: float) -> None:
        hid = self.driver.get_hid()
        hid.set_rumble(GenericHID.RumbleType.LEFT_RUMBLE, amount)
        hid.set_rumble(GenericHID.RumbleType.RIGHT_RUMBLE, amount)
```

```python
# robotcontainer.py (relevant bindings inside configure_button_bindings)
import commands2.cmd as cmd

from commands.runintake import RunIntake
from operatorinterface import OperatorInterface
from subsystems.intake.intakeiosim import IntakeIOSim
from subsystems.intake.intakesubsystem import IntakeSubsystem


class RobotContainer:
    def __init__(self) -> None:
        self.oi = OperatorInterface(0)
        self.intake = IntakeSubsystem(IntakeIOSim())
        self.configure_button_bindings()

    def configure_button_bindings(self) -> None:
        # Spin intake only while Left Bumper is held
        self.oi.intake_trigger().while_true(RunIntake(self.intake, 6.0))

        # Pulse rumble for 0.25 s when A is pressed, then stop rumble cleanly
        self.oi.pulse_rumble_trigger().on_true(
            cmd.run_end(
                lambda: self.oi.set_rumble(0.75),
                lambda: self.oi.set_rumble(0.0),
            )
            .with_timeout(0.25)
            .with_name("PulseRumble")
        )
```

</details>

---

## Challenge 4: Tuning a Flywheel / Elevator Setpoint in AdvantageScope

### Goal
Use PyKit's `LoggedNetworkNumber` so you can change a flywheel RPM (or elevator height) live from AdvantageScope during simulation—without restarting your robot code—and log both the setpoint and simulated response for replay.

### Requirements
1. **Bite 1 — Create a Tunable Setpoint:**
   - Use `LoggedNetworkNumber("/Tuning/FlywheelRPM", 3000.0)` from `pykit.networktables.loggednetworknumber`.
2. **Bite 2 — Apply & Log in `periodic()`:**
   - Read the live value each cycle with `target_rpm = self.target_rpm_tunable.get()`.
   - Simulate a simple first-order ramp toward `target_rpm` (e.g., `self.current_rpm += (target_rpm - self.current_rpm) * 0.1`) so you can see a smooth curve in AdvantageScope.
   - Log both `Logger.record_output("Flywheel/TargetRPM", target_rpm)` and `Logger.record_output("Flywheel/CurrentRPM", self.current_rpm)`.

### How to Test in `uv run robotpy --main src/robot.py sim` & AdvantageScope
1. Run `uv run robotpy --main src/robot.py sim` and enable **Teleoperated**.
2. Open **AdvantageScope** and connect to `localhost` (NT4).
3. Drag `/RealOutputs/Flywheel/TargetRPM` and `/RealOutputs/Flywheel/CurrentRPM` onto a **Line Graph**.
4. Open the `/Tuning/FlywheelRPM` entry in AdvantageScope (or NetworkTables), change `3000.0` to `4500.0`, and watch `CurrentRPM` smoothly climb to match `4500.0` in real time!

<details>
<summary>Solution</summary>

```python
# subsystems/flywheel/flywheelsubsystem.py
from commands2 import Subsystem
from pykit.logger import Logger
from pykit.networktables.loggednetworknumber import LoggedNetworkNumber


class FlywheelSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.set_name(type(self).__name__)
        self.target_rpm_tunable = LoggedNetworkNumber("/Tuning/FlywheelRPM", 3000.0)
        self.current_rpm = 0.0

    def periodic(self) -> None:
        target_rpm = self.target_rpm_tunable.get()

        # Simple 20 ms ramp to visualize closed-loop response in simulation
        self.current_rpm += (target_rpm - self.current_rpm) * 0.1

        Logger.record_output("Flywheel/TargetRPM", target_rpm)
        Logger.record_output("Flywheel/CurrentRPM", self.current_rpm)
```

</details>

---

## Official Documentation Links

- [RobotPy Documentation](https://robotpy.readthedocs.io/en/stable/)
- [WPILib Commands v2 Overview](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)
- [AdvantageScope Documentation](https://docs.advantagescope.org/)
- [Phoenix 6 Python API](https://api.ctr-electronics.com/phoenix6/release/python/)

{{#authors lmaxwell24}}
