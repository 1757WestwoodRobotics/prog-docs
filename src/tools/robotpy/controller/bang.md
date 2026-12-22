# Bang-Bang Control

## What Is Bang-Bang Control & Why Use It?

**Bang-bang** is the simplest closed-loop controller—just like a home thermostat:
- If the flywheel is slower than your target speed, turn the motor **100% ON**.
- Once it hits or exceeds the target speed, turn the motor **OFF** (`0.0`).

**Why does it work well on shooter flywheels?** A heavy flywheel has lots of rotational momentum, so shutting power off doesn't stop it immediately—it coasts smoothly, while full power lets it spin right back up quickly after firing a game piece! (For arms or elevators, bang-bang slams back and forth violently, so use [PID](./pid.md) or [Profiled PID](./profiled.md) instead.)

## RobotPy 2027 Example (`wpimath.BangBangController`)

```python
from commands2 import Subsystem
import wpilib
from wpimath import BangBangController


class FlywheelShooter(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.motor = wpilib.PWMMotorController(3)
        self.encoder = wpilib.QuadratureEncoder(4, 5)
        self.controller = BangBangController(tolerance=1.0)
        self.target_rps = 0.0

    def set_target_rps(self, rps: float) -> None:
        self.target_rps = rps

    def periodic(self) -> None:
        if self.target_rps <= 0.0:
            self.motor.set_throttle(0.0)
            return
        output = self.controller.calculate(self.encoder.get_rate(), self.target_rps)
        self.motor.set_throttle(output)

    def at_setpoint(self) -> bool:
        return self.controller.at_setpoint()
```

## Official Documentation

- [WPILib Bang-Bang Controller](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/bang-bang-controller.html)

{{#authors lmaxwell24}}
