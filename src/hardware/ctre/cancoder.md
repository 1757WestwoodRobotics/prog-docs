# CANcoder

The **CANcoder** is CTRE's non-contact, absolute magnetic encoder. Why do we use an absolute encoder instead of relying only on a motor's built-in relative encoder? A relative encoder resets to zero every time the robot boots up, whereas a CANcoder measures the true physical angle of a magnet on your mechanism—so your swerve wheels or arm know their exact position immediately at power-on.

## Bite 1: Creating and Configuring a CANcoder

In Phoenix 6 (RobotPy 2027), construct a `CANcoder` with its CAN ID and a `CANBus`, then apply a `CANcoderConfiguration`:

```python
from phoenix6 import CANBus
from phoenix6.configs import CANcoderConfiguration
from phoenix6.hardware import CANcoder
from wpilib import CANPort

ENCODER_CAN_ID = 10

cancoder = CANcoder(ENCODER_CAN_ID, CANBus(CANPort.CAN_S0))

config = CANcoderConfiguration()
# Offset in rotations so "0.0" matches your mechanical zero
config.magnet_sensor.magnet_offset = 0.0
# Wrap absolute range to [-0.5, +0.5) rotations instead of [0, 1)
config.magnet_sensor.absolute_sensor_discontinuity_point = 0.5

cancoder.configurator.apply(config)
```

## Bite 2: Reading Position and Velocity

Phoenix 6 returns **StatusSignals** in rotations and rotations per second. Call `.value` (or refresh signals with `BaseStatusSignal.refresh_all(...)`) to read the latest measurement:

```python
from phoenix6 import BaseStatusSignal

abs_pos_signal = cancoder.get_absolute_position()
vel_signal = cancoder.get_velocity()

BaseStatusSignal.refresh_all(abs_pos_signal, vel_signal)

rotations = abs_pos_signal.value
rotations_per_sec = vel_signal.value
```

## Bite 3: Zeroing and Best Practices
- **Align first, zero once:** Physically align your swerve module or mechanism to its zero position, read the raw angle in **Phoenix Tuner X**, and store the negative of that value in `magnet_offset`.
- **Check magnet health:** Use Phoenix Tuner X's self-test snapshot to verify the magnet is centered and within the recommended air gap.
- **Check signal health:** In code, `BaseStatusSignal.is_all_good(abs_pos_signal, vel_signal)` confirms the sensor is connected and reporting fresh frames.

## Official Documentation
- [Phoenix 6 CANcoder Docs](https://v6.docs.ctr-electronics.com/en/stable/docs/api-reference/device-specific/cancoder/cancoder-overview.html)

{{#authors lmaxwell24}}
