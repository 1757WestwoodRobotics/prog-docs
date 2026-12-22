# Talon FX

The **Talon FX** is CTRE's integrated brushless motor controller, built directly into motors like the **Kraken X60** and **Falcon 500**. Because the controller lives on the motor itself, it gives you:

- **Integrated encoder:** High-resolution position and velocity feedback with no extra wiring.
- **Onboard PID:** Runs closed-loop control at 1000Hz+ on the motor controller, eliminating 20ms main-loop lag.
- **Motion Magic:** Smooth trapezoidal or exponential motion profiles so heavy mechanisms accelerate and decelerate without jerking.

## Bite 1: Connecting and Configuring

In Phoenix 6 (RobotPy 2027), you construct a `TalonFX` with a CAN ID and a `CANBus` (using `wpilib.CANPort` on SystemCore), then apply a `TalonFXConfiguration` via `configurator.apply(...)`:

```python
from phoenix6 import CANBus
from phoenix6.configs import Slot0Configs, TalonFXConfiguration
from phoenix6.hardware import TalonFX
from wpilib import CANPort

MOTOR_CAN_ID = 1

motor = TalonFX(MOTOR_CAN_ID, CANBus(CANPort.CAN_S0))

config = TalonFXConfiguration()
config.slot0 = (
    Slot0Configs()
    .with_k_p(0.1)
    .with_k_i(0.0)
    .with_k_d(0.0)
)
motor.configurator.apply(config)
```

## Bite 2: Sending Control Requests

Phoenix 6 replaces legacy `ControlMode` enums with reusable **Control Request** objects (`DutyCycleOut`, `VoltageOut`, `PositionVoltage`, `MotionMagicVoltage`). Create the request once and update it with `.with_*()` methods:

```python
from phoenix6.controls import DutyCycleOut, PositionVoltage

duty_cycle = DutyCycleOut(0.0)
position_request = PositionVoltage(0.0).with_slot(0)

# Open-loop: 50% output
motor.set_control(duty_cycle.with_output(0.5))

# Closed-loop: move to 10.0 rotations
motor.set_control(position_request.with_position(10.0))
```

## Bite 3: Complete RobotPy 2027 Example

```python
import wpilib
from phoenix6 import CANBus
from phoenix6.configs import Slot0Configs, TalonFXConfiguration
from phoenix6.controls import DutyCycleOut, PositionVoltage
from phoenix6.hardware import TalonFX


class MyRobot(wpilib.TimedRobot):
    def robot_init(self) -> None:
        self.talon = TalonFX(1, CANBus(wpilib.CANPort.CAN_S0))
        self.controller = wpilib.XboxController(0)

        config = TalonFXConfiguration()
        config.slot0 = Slot0Configs().with_k_p(0.5).with_k_i(0.0).with_k_d(0.0)
        self.talon.configurator.apply(config)

        self.duty_cycle = DutyCycleOut(0.0)
        self.position_request = PositionVoltage(0.0).with_slot(0)

    def teleop_periodic(self) -> None:
        if self.controller.get_a_button_pressed():
            # Move to 10 rotations using onboard Slot 0 PID
            self.talon.set_control(self.position_request.with_position(10.0))
        elif abs(self.controller.get_left_y()) > 0.1:
            # Manual open-loop control
            self.talon.set_control(
                self.duty_cycle.with_output(-self.controller.get_left_y())
            )


if __name__ == "__main__":
    wpilib.RobotBase.main(MyRobot)
```

## Official Documentation
- [Phoenix 6 Talon FX Docs](https://v6.docs.ctr-electronics.com/en/stable/docs/api-reference/device-specific/talonfx/talonfx-overview.html)

{{#authors lmaxwell24}}
