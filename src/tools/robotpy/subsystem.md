# Subsystems

## Why Do We Use Subsystems?

A **Subsystem** is a Python class (inheriting from `commands2.Subsystem`) that owns one physical mechanism on the robot—such as an intake, an elevator, or the drivetrain.

Subsystems solve two big problems:
1. **Safety (Preventing Tug-of-War):** Imagine an autonomous routine and a manual joystick button both trying to spin the intake motor at the same time in opposite directions. Because commands declare which subsystem they *require*, WPILib's `CommandScheduler` guarantees only **one** command controls a subsystem at any instant.
2. **Clean Separation:** A command only needs to say `intake.run_rollers(6.0)`—it shouldn't care about motor CAN IDs, gear ratios, or inversion flags.

---

## Bite 1: A Simple Subsystem (`IntakeSubsystem`)

If you are building a subsystem for the first time, it only needs three things:
- `__init__`: Create the hardware and name the subsystem.
- `periodic()`: Runs automatically **every 20 ms** (good for reading sensors or logging telemetry).
- Action methods (`intake()`, `stop()`, `has_game_piece()`): Clean methods that commands can call.

```python
from commands2 import Subsystem
from phoenix6 import CANBus
from phoenix6.controls import VoltageOut
from phoenix6.hardware.talon_fx import TalonFX
import wpilib
from wpilib import CANPort


class SimpleIntakeSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.set_name(type(self).__name__)
        self.motor = TalonFX(15, CANBus(CANPort.CAN_S0))
        self.beam_break = wpilib.DigitalInput(7)
        self.voltage_req = VoltageOut(0)

    def run_volts(self, volts: float) -> None:
        self.motor.set_control(self.voltage_req.with_output(volts))

    def stop(self) -> None:
        self.motor.set_control(self.voltage_req.with_output(0.0))

    def has_game_piece(self) -> bool:
        return not self.beam_break.get()
```

---

## Bite 2: Why Does Team 1757 Separate `*IO` and `PyKit`?

Once a subsystem works on a test bench, competition teams run into two frustrating problems:
- **Problem A:** *"The mechanical team is still building the robot, so I can't run my code because `TalonFX` hardware isn't attached!"*
- **Problem B:** *"Something went wrong in Qualification Match 42, and I want to re-run my Python code on those exact match sensor readings on my laptop to find the bug!"*

**PyKit's Hardware IO Pattern** solves both by splitting one subsystem into two small files:
1. **`IntakeIO` (The Plug Socket):** Holds an `@autolog` dataclass of sensor values (`has_piece`, `motor_volts`) and defines empty methods (`set_voltage()`).
2. **`IntakeIOTalonFX` / `IntakeIOSim` (The Plugs):** One implementation talks to the real `TalonFX`; another simulates fake motor physics on your laptop; and a blank `IntakeIO()` is used during log replay.

```mermaid
graph LR
    A[IntakeSubsystem - Control Logic] -->|Reads & Commands| B[IntakeIO Interface]
    B -.->|ROBOT_MODE == REAL| C[IntakeIOTalonFX]
    B -.->|ROBOT_MODE == SIMULATION| D[IntakeIOSim]
    B -.->|ROBOT_MODE == REPLAY| E["Blank IntakeIO (PyKit fills inputs from .wpilog!)"]
```

### Example: Simple `IntakeIO` + `IntakeSubsystem`

```python
from dataclasses import dataclass
from commands2 import Subsystem
from pykit.autolog import autolog
from pykit.logger import Logger


class IntakeIO:
    """What sensors we read from the intake (automatically logged by PyKit)."""

    @autolog
    @dataclass
    class IntakeIOInputs:
        has_game_piece: bool = False
        applied_volts: float = 0.0

    def update_inputs(self, inputs: IntakeIOInputs) -> None:
        """Real hardware or sim fills `inputs` here."""

    def set_voltage(self, volts: float) -> None:
        """Command the intake motor."""


class IntakeSubsystem(Subsystem):
    """Control logic only — works identically in real, sim, and replay!"""

    def __init__(self, io: IntakeIO) -> None:
        super().__init__()
        self.set_name(type(self).__name__)
        self.io = io
        self.inputs = IntakeIO.IntakeIOInputs()

    def periodic(self) -> None:
        # 1. Read hardware (or overwrite from .wpilog during replay)
        self.io.update_inputs(self.inputs)
        Logger.process_inputs("Intake", self.inputs)

    def run_volts(self, volts: float) -> None:
        self.io.set_voltage(volts)

    def has_game_piece(self) -> bool:
        return self.inputs.has_game_piece
```

Look how clean `IntakeSubsystem` stays: **zero** `phoenix6` imports! During log replay, `Logger.process_inputs("Intake", self.inputs)` automatically injects the recorded `has_game_piece` and `applied_volts` from the match log so your subsystem runs the exact same math offline.

---

## Bite 3: How This Scales to Team 1757's `DriveSubsystem`

Team 1757 uses the exact same `Subsystem` + `*IO` pattern for the 4-corner swerve drivetrain:
- `DriveIO` (`DriveIOPigeon` on real robot) logs the Pigeon2 gyro heading.
- 4x `SwerveModule` objects each wrap a `SwerveModuleIO` (`SwerveModuleIOCTRE` on real robot, `SwerveModuleIOSim` in sim).
- `DriveSubsystem` converts driver `ChassisVelocities` into 4 `SwerveModuleVelocity` targets using `DRIVE_KINEMATICS`, desaturates speeds so no wheel exceeds `MAX_WHEEL_LINEAR_VELOCITY`, and annotates outputs with `@autolog_output` for AdvantageScope:

```python
from enum import Enum, auto

from commands2 import Subsystem
from pykit.autolog import autolog_output, autologgable_output
from pykit.logger import Logger
from wpimath import (
    ChassisVelocities,
    Rotation2d,
    SwerveDrive4Kinematics,
    SwerveModulePosition,
    SwerveModuleVelocity,
)

from constants.drive import DRIVE_KINEMATICS, MAX_WHEEL_LINEAR_VELOCITY, SWERVE_MODULES
from robotstate import RobotState
from subsystems.drive.driveio import DriveIO
from subsystems.drive.swervemodule import SwerveModule
from subsystems.drive.swervemoduleio import SwerveModuleIO


@autologgable_output
class DriveSubsystem(Subsystem):
    class CoordinateMode(Enum):
        RobotRelative = auto()
        FieldRelative = auto()

    def __init__(
        self,
        io: DriveIO,
        module_io: tuple[
            SwerveModuleIO, SwerveModuleIO, SwerveModuleIO, SwerveModuleIO
        ],
    ) -> None:
        super().__init__()
        self.set_name(type(self).__name__)
        self.io = io
        self.inputs = DriveIO.DriveIOInputs()
        self.modules = tuple(
            SwerveModule(cfg.name, mod_io)
            for cfg, mod_io in zip(SWERVE_MODULES, module_io)
        )
        self.expected_swerve_states: tuple[SwerveModuleVelocity, ...] = ()

    def periodic(self) -> None:
        self.io.update_inputs(self.inputs)
        Logger.process_inputs("Drive", self.inputs)
        for module in self.modules:
            module.periodic()

    def defense_state(self) -> None:
        """Lock wheels in an X pattern so the robot is hard to push."""
        for module, deg in zip(self.modules, (45, -45, 135, -135)):
            module.set_swerve_angle_target(Rotation2d.from_degrees(deg))
            module.set_wheel_linear_velocity_target(0.0)

    def arcade_drive_with_speeds(
        self, speeds: ChassisVelocities, coordinate_mode: CoordinateMode
    ) -> None:
        robot_speeds = (
            speeds.to_robot_relative(RobotState.get_rotation())
            if coordinate_mode == self.CoordinateMode.FieldRelative
            else speeds
        )
        raw_states = DRIVE_KINEMATICS.to_swerve_module_velocities(robot_speeds)
        desaturated = SwerveDrive4Kinematics.desaturate_wheel_velocities(
            raw_states, MAX_WHEEL_LINEAR_VELOCITY
        )
        self.expected_swerve_states = desaturated
        for module, state in zip(self.modules, desaturated):
            module.apply_state(state)

    @autolog_output(key="drive/swerve/actual")
    def get_module_states(self) -> tuple[SwerveModuleVelocity, ...]:
        return tuple(m.state for m in self.modules)
```

## Key Rules to Remember

1. **Inherit from `commands2.Subsystem`** (`SubsystemBase` was removed in `commands2` 2024+).
2. **Update inputs at the top of `periodic()`** before reading `self.inputs`.
3. **Never touch hardware from commands**—always call methods on the subsystem.

## Official Documentation

- [WPILib Subsystems Guide](https://docs.wpilib.org/en/stable/docs/software/commandbased/subsystems.html)
- [RobotPy `commands2` Reference](https://robotpy.readthedocs.io/en/stable/commands2/index.html)
- [AdvantageKit / PyKit Hardware IO](https://docs.advantagekit.org/data-flow/recording-inputs/io-interfaces)

{{#authors lmaxwell24}}
