# Constants Organization

**Why not just type numbers directly where we use them?**
Imagine writing `motor_id = 12` or `wheel_radius = 0.0508` in five different files. If electrical moves a wire to CAN ID `14`, or mechanical swaps 4-inch wheels for 3-inch wheels, hunting down every copy causes bugs—and two teammates editing the same huge file causes Git merge conflicts.

Instead, Team 1757 puts every fixed setting in a **`constants/`** folder, grouped by subsystem, using **`ALL_CAPS`** names and explicit **SI units** (meters, radians, seconds).

## Bite 1: A Simple Subsystem Constants File

For a basic mechanism like an intake, a constants file only needs a few clearly named values:

```python
# src/constants/intake.py
from wpimath.units import inches_to_meters

INTAKE_MOTOR_CAN_ID = 15
INTAKE_CURRENT_LIMIT_AMPS = 25
INTAKE_ROLLER_SPEED = 0.80  # Duty cycle (-1.0 to 1.0)
INTAKE_WHEEL_DIAMETER_M = inches_to_meters(2.0)
```

Then any subsystem or command simply imports what it needs:

```python
from constants.intake import INTAKE_MOTOR_CAN_ID, INTAKE_ROLLER_SPEED
```

Notice why `wpimath.units` (`inches_to_meters`, `degrees_to_radians`) is so helpful: mechanical teammates measure CAD in inches or degrees, while WPILib math expects **meters** and **radians**. Converting once in `constants/` guarantees every calculation uses matching units.

---

## Bite 2: Package Configuration (`constants/__init__.py`)

`constants/__init__.py` stores settings shared across the entire robot: loop timing (50 Hz = once every 20 ms), the built-in CAN bus, and whether we are running on the real robot, in simulation, or in PyKit log replay.

```python
"""Robot-wide runtime configuration, timing, and CAN bus constants.

Axes Convention (right-hand rule):
    Translation: +X forward, +Y left, +Z up
    Rotation: CCW positive around each axis (Z=0 aligned with +X)
"""

from enum import Enum
import os

from phoenix6 import CANBus
from wpilib import CANPort, RobotBase

ROBOT_UPDATE_PERIOD = 1 / 50  # 0.02 seconds (50 Hz)
ROBOT_UPDATE_FREQUENCY = 1 / ROBOT_UPDATE_PERIOD
ROBOT_DIAGNOSTIC_UPDATE_FREQUENCY = 10

# Built-in SystemCore CAN port
RIO_CAN_BUS = CANBus(CANPort.CAN_S0)


class RobotMode(Enum):
    """Execution mode for robot code."""

    REAL = 1
    SIMULATION = 2
    REPLAY = 3


_SIM_MODE = RobotMode.REPLAY if os.environ.get("LOG_PATH") else RobotMode.SIMULATION
ROBOT_MODE = RobotMode.REAL if RobotBase.is_real() else _SIM_MODE

TUNING_MODE = False
```

---

## Bite 3: Grouping Repeated Hardware with Dataclasses (`constants/drive.py`)

A swerve drivetrain has **4 identical corners** (Front Left, Front Right, Back Left, Back Right). Rather than creating 40 separate variables (`FL_DRIVE_ID`, `FR_DRIVE_ID`, ...), we bundle a corner's settings into a `@dataclass(frozen=True, slots=True)`:
- `frozen=True` makes it read-only so code can't accidentally overwrite a CAN ID mid-match.
- `slots=True` keeps it lightweight in memory.

```python
from dataclasses import dataclass
import math

from phoenix6 import CANBus
from phoenix6.configs.talon_fx_configs import CurrentLimitsConfigs
from wpimath import DCMotor, SwerveDrive4Kinematics, Translation2d
from wpimath.units import inches_to_meters


@dataclass(frozen=True, slots=True)
class PIDGains:
    """Closed-loop PID + feedforward gains."""

    p: float
    i: float = 0.0
    d: float = 0.0
    v: float = 0.0
    s: float = 0.0


@dataclass(frozen=True, slots=True)
class SwerveModuleConfig:
    """Hardware IDs, inversions, gearing, and geometry for one swerve corner."""

    name: str
    wheel_position: Translation2d
    drive_motor_id: int
    drive_inverted: bool
    drive_gearing: float
    steer_motor_id: int
    steer_inverted: bool
    steer_gearing: float
    encoder_id: int
    encoder_offset: float
    canbus: CANBus


# Physical dimensions (converted once from inches to meters)
WHEEL_DIAMETER = inches_to_meters(4.0)
WHEEL_RADIUS = WHEEL_DIAMETER / 2
DRIVE_GEARING_RATIO = (54 / 14) * (25 / 32) * (30 / 15)
STEER_GEARING_RATIO = 26.0

# Derive physical max speed from motor datasheet specs (Kraken X60)
MAX_MOTOR_ANGULAR_VELOCITY = DCMotor.kraken_x60().free_speed  # rad/s
MAX_WHEEL_ANGULAR_VELOCITY = MAX_MOTOR_ANGULAR_VELOCITY / DRIVE_GEARING_RATIO
MAX_WHEEL_LINEAR_VELOCITY = WHEEL_RADIUS * MAX_WHEEL_ANGULAR_VELOCITY

CANIVORE_BUS = CANBus("canivore")
DRIVE_CURRENT_LIMIT = (
    CurrentLimitsConfigs()
    .with_supply_current_limit(40)
    .with_supply_current_limit_enable(True)
)

DRIVE_PID = PIDGains(p=0.1, v=0.12)
STEER_PID = PIDGains(p=100.0, d=0.5, s=0.1)

FRONT_LEFT_WHEEL_POSITION = Translation2d(inches_to_meters(9.375), inches_to_meters(12.375))

FRONT_LEFT_CONFIG = SwerveModuleConfig(
    name="FrontLeft",
    wheel_position=FRONT_LEFT_WHEEL_POSITION,
    drive_motor_id=10,
    drive_inverted=False,
    drive_gearing=DRIVE_GEARING_RATIO,
    steer_motor_id=11,
    steer_inverted=True,
    steer_gearing=STEER_GEARING_RATIO,
    encoder_id=12,
    encoder_offset=0.417969,
    canbus=CANIVORE_BUS,
)
```

## Best Practices

1. **Use `ALL_CAPS` for constants**: Signals to every reader that the value shouldn't change at runtime.
2. **Convert to SI units at the source**: Use `wpimath.units` (`inches_to_meters`, `degrees_to_radians`) so downstream code never guesses units.
3. **Derive values instead of hardcoding**: Compute `MAX_WHEEL_LINEAR_VELOCITY` from `DCMotor` and `DRIVE_GEARING_RATIO` so changing a gear ratio automatically updates velocity limits.
4. **Keep hardware instances out of `constants/`**: Store IDs, numbers, and configs here—create actual `TalonFX(...)` objects inside `*IO` or subsystems.

## Official Documentation

- [WPILib Constants Best Practices](https://docs.wpilib.org/en/stable/docs/software/commandbased/organizing-command-based.html)
- [RobotPy `wpimath.units` Reference](https://robotpy.readthedocs.io/en/stable/wpimath/units.html)

{{#authors lmaxwell24}}
