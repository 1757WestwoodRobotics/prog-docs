# Sensors and Encoders

## Why Do Robots Need Sensors?

Imagine trying to drive blindfolded by counting *"1 Mississippi, 2 Mississippi"* and hoping you stopped at the right spot. If the battery is slightly low, the carpet has more friction, or another robot bumps you, timing guesses fail. **Sensors** give your code live measurements of what is actually happening—whether a game piece entered the intake, how far an elevator moved, or which way the robot is pointing.

```mermaid
graph TD
    A[Robot Sensors] --> B[Is Something There?]
    A --> C[How Far / How Fast?]
    A --> D[Which Way Am I Facing?]

    B --> B1[Limit Switches & Break-Beams - DigitalInput]
    C --> C1[Motor Encoders & QuadratureEncoder]
    C --> C2[Absolute Magnetic Encoders - CANcoder]
    D --> D1[IMU / Gyro - Pigeon2]
```

---

## Bite 1: Limit Switches & Break-Beams (`DigitalInput`)

The simplest sensor returns just `True` or `False` (connected to a SmartIO/DIO port):
- **Limit switch:** Pressed when an elevator or arm hits the bottom/top of its travel.
- **Photoelectric break-beam:** Shines a beam of light across an intake; returns a signal when a game piece blocks the beam.

> **Why `not self.switch.get()`?**
> Many FRC switches and break-beams are **active-low** (wired so pressing/triggering connects the signal pin to ground `False`). Always test your sensor in simulation/AdvantageScope first to verify whether triggered = `True` or `False`!

### Stopping Chatter with `Debouncer`
Mechanical switches and bouncing game pieces can flicker `True -> False -> True` in a single 20 ms loop. WPILib's `wpimath.Debouncer` ignores brief flickers by requiring the signal to stay steady for a short time (e.g., 40 ms):

```python
from commands2 import Subsystem
import wpilib
from wpimath import Debouncer


class IntakeSensorExample(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.motor = wpilib.PWMMotorController(0)
        self.beam_break = wpilib.DigitalInput(7)
        # Require beam to stay broken for 40 ms before reporting True
        self.debouncer = Debouncer(0.04, Debouncer.DebounceType.kRising)

    def has_game_piece(self) -> bool:
        raw_blocked = not self.beam_break.get()
        return self.debouncer.calculate(raw_blocked)
```

---

## Bite 2: Encoders (Measuring Distance & Angle)

An **encoder** counts how many rotations a shaft turns. There are two big categories every FRC programmer should know:

1. **Relative Encoders** (`TalonFX` built-in encoder, `wpilib.QuadratureEncoder`):
   - *How they work:* Count ticks/rotations starting from `0` wherever the mechanism happens to be when power turns on.
   - *Tradeoff:* Cheap and high-resolution, **but they forget their position when the robot reboots.** Great for shooter flywheels, drive wheels, or elevators that start against a known bottom hard stop.
2. **Absolute Encoders** (`CANcoder`, `DutyCycleEncoder`):
   - *How they work:* Measure the exact magnetic angle of the shaft (`0` to `1` rotation) immediately on power-up—even if someone turned the wheel by hand while the robot was off!
   - *Why swerve needs them:* If a swerve wheel pointed sideways when powered off, a relative encoder would think that sideways angle was `0°` and drive crooked! A `CANcoder` remembers the true straight-ahead wheel angle every boot.

### Quadrature Encoder (`wpilib.QuadratureEncoder`)

```python
from commands2 import Subsystem
import wpilib


class ElevatorEncoderExample(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.encoder = wpilib.QuadratureEncoder(0, 1)

        # Convert raw pulses directly into meters
        pulses_per_rev = 2048
        meters_per_rev = 0.1
        self.encoder.set_distance_per_pulse(meters_per_rev / pulses_per_rev)
        self.encoder.reset()

    def get_height_meters(self) -> float:
        return self.encoder.get_distance()

    def get_speed_mps(self) -> float:
        return self.encoder.get_rate()
```

### Absolute `CANcoder` (Team 1757 Swerve Steering)

When mechanical assembles a swerve module, the magnet inside the `CANcoder` might sit at an arbitrary angle like `0.418` rotations when the wheel is pointed straight forward. We measure that number once and store it as `magnet_offset` so the `CANcoder` always reads `0.0` when the wheel points straight forward.

```python
from phoenix6 import BaseStatusSignal, CANBus
from phoenix6.configs import CANcoderConfiguration
from phoenix6.hardware.cancoder import CANcoder
from phoenix6.signals import SensorDirectionValue
from wpimath import Rotation2d


class SwerveCANcoderExample:
    def __init__(self, cancoder_id: int, magnet_offset: float, bus: CANBus) -> None:
        self.cancoder = CANcoder(cancoder_id, bus)

        config = CANcoderConfiguration()
        # Wrap range at [-0.5, +0.5) rotations (-180 deg to +180 deg)
        config.magnet_sensor.absolute_sensor_discontinuity_point = 0.5
        config.magnet_sensor.magnet_offset = -magnet_offset
        config.magnet_sensor.sensor_direction = (
            SensorDirectionValue.COUNTER_CLOCKWISE_POSITIVE
        )
        self.cancoder.configurator.apply(config, 0.25)

        self.abs_pos = self.cancoder.get_absolute_position()
        BaseStatusSignal.set_update_frequency_for_all(50, self.abs_pos)
        self.cancoder.optimize_bus_utilization()

    def get_angle(self) -> Rotation2d:
        self.abs_pos.refresh()
        return Rotation2d.from_rotations(self.abs_pos.value)
```

---

## Bite 3: Gyros & IMUs (`Pigeon2`)

A **gyroscope / IMU** (Inertial Measurement Unit) measures which direction the robot is rotated on the field (**yaw**), plus tilt (**pitch** and **roll**).

**Why does a gyro matter for drivers?**
Without a gyro, pressing "up" on the joystick drives toward the *front of the robot*—so when the robot spins 180°, the driver's controls feel backwards! With a `Pigeon2` gyro, **field-relative driving** lets "up" always drive away from the driver station no matter which way the robot is spun.

```python
from math import radians
from phoenix6 import BaseStatusSignal, CANBus
from phoenix6.configs import Pigeon2Configuration
from phoenix6.hardware.pigeon2 import Pigeon2
from wpimath import Rotation2d


class GyroExample:
    def __init__(self, can_id: int, bus: CANBus) -> None:
        self.gyro = Pigeon2(can_id, bus)
        self.gyro.configurator.apply(Pigeon2Configuration(), 0.25)
        self.gyro.set_yaw(0)

        self.yaw_sig = self.gyro.get_yaw()
        self.yaw_rate_sig = self.gyro.get_angular_velocity_z_world()
        BaseStatusSignal.set_update_frequency_for_all(50, self.yaw_sig, self.yaw_rate_sig)
        self.gyro.optimize_bus_utilization()

    def get_heading(self) -> Rotation2d:
        BaseStatusSignal.refresh_all([self.yaw_sig, self.yaw_rate_sig])
        return Rotation2d.from_degrees(self.yaw_sig.value)

    def get_yaw_rate_rad_per_sec(self) -> float:
        return radians(self.yaw_rate_sig.value)
```

---

## Bite 4: Cleaning Noisy Data & Combining Sensors (Sensor Fusion)

### Filtering Noisy Analog Sensors
Analog sensors (ultrasonic, potentiometers) often have noisy spikes. `wpimath` includes built-in filters so you don't have to write math from scratch:

```python
import wpilib
from wpimath import LinearFilter, MedianFilter

distance_sensor = wpilib.AnalogInput(0)
median = MedianFilter(5)                          # Rejects single-loop spikes
low_pass = LinearFilter.single_pole_iir(0.1, 0.02) # Smooths jitter (0.1s time constant)

raw_volts = distance_sensor.get_voltage()
clean_volts = low_pass.calculate(median.calculate(raw_volts))
```

### Why Combine Encoders + Gyro + Vision? (`SwerveDrive4PoseEstimator`)
- **Wheel encoders + Gyro (Odometry):** Update super fast (50 Hz), never lose sight of tags, **but slowly drift** when wheels slip on bumps or defense.
- **Vision (AprilTags):** Never drifts long-term, **but** updates slower and can be briefly blocked by other robots.

`wpimath.SwerveDrive4PoseEstimator` blends both together automatically! Note that in RobotPy 2027, `RobotController.get_time()` returns **nanoseconds**, so multiply by `1e-9` to convert to seconds:

```python
from wpilib import RobotController
from wpimath import Pose2d, Rotation2d, SwerveDrive4PoseEstimator

# Setup once:
estimator = SwerveDrive4PoseEstimator(
    kinematics,
    Rotation2d(),
    initial_module_positions,
    Pose2d(),
    (0.05, 0.05, 0.087),  # Trust in wheel odometry [x, y, theta]
    (0.5, 0.5, 0.5),      # Trust in vision [x, y, theta]
)

# Every 20 ms loop:
now_sec = RobotController.get_time() * 1e-9
estimator.update_with_time(now_sec, gyro_heading, module_positions)

# Whenever a camera sees an AprilTag:
# estimator.add_vision_measurement(vision_pose, vision_timestamp_sec)
robot_pose = estimator.get_estimated_position()
```

## Official Documentation

- [WPILib Hardware Sensors Guide](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/index.html)
- [Phoenix 6 CANcoder & Pigeon 2 Docs](https://v6.docs.ctr-electronics.com/)
- [RobotPy `wpimath` Filters & Estimators](https://robotpy.readthedocs.io/en/stable/wpimath/index.html)
- [Vision Integration](./vision.md)

{{#authors lmaxwell24}}
