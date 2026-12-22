# Controllers

## Why Do We Need Closed-Loop Controllers?

Suppose you tell an elevator motor *"run at 30% power"* until it reaches the top scoring level. What happens?
- On a full battery, it slams into the top hard stop.
- On a half-drained battery—or carrying a heavy game piece—it stalls halfway up!

A **closed-loop controller** constantly compares **where you want to be** (*setpoint*) against **where your sensor says you actually are** (*feedback*) and adjusts motor voltage automatically every 20 ms (or 1,000 Hz on a `TalonFX`).

```mermaid
flowchart LR
    A[Setpoint r] --> G[Error e = r - y]
    Y[Sensor y] --> G
    G --> B[Controller]
    B --> C[Motor]
    C --> Y
```

## Which Controller Should You Pick? (Step-by-Step Progression)

| Controller | Intuition (Plain English) | Best Use Cases |
|---|---|---|
| **[Bang-Bang](./bang.md)** | *"Too slow? Full gas! Fast enough? Coast!"* | Heavy shooter flywheels |
| **[PID](./pid.md)** | *"Push harder when far away, slow down smoothly as we arrive"* | Heading lock, simple positioning |
| **[PIDF](./pidf.md)** | *"Use physics feedforward to hold against gravity/friction, PID cleans up the rest"* | Elevators, arms, precision flywheels |
| **[Profiled PID](./profiled.md)** | *"Cap max speed and acceleration so tall arms don't whip or slam"* | Elevators, arms, turrets |
| **[LTV Trajectory](./ramsette.md)** | *"Keep a tank robot on a curved field path"* | Tank/differential drivetrains |
| **[Higher-Order (LQR / Swerve)](./high.md)** | *"Optimal multi-state math & 3-axis swerve path tracking"* | State-space flywheels & swerve auto |

## Minimal RobotPy 2027 Pattern

```python
from commands2 import Subsystem
import wpilib
from wpimath import PIDController


class ControlledSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.motor = wpilib.PWMMotorController(0)
        self.encoder = wpilib.QuadratureEncoder(0, 1)

        self.controller = PIDController(kp=0.1, ki=0.0, kd=0.0)
        self.controller.set_tolerance(0.05)

    def periodic(self) -> None:
        output = self.controller.calculate(self.encoder.get_distance())
        self.motor.set_throttle(max(-1.0, min(1.0, output)))

    def set_setpoint(self, setpoint: float) -> None:
        self.controller.set_setpoint(setpoint)

    def at_setpoint(self) -> bool:
        return self.controller.at_setpoint()
```

> **Onboard vs. Python Loops:** When using `TalonFX` or `SparkMax`, prefer running PID / Motion Magic onboard the motor controller (1,000 Hz+ loop rate) for wheels, arms, and elevators, and use `wpimath` controllers in Python for robot heading and field pose control.

## Official Documentation

- [WPILib Control System Overview](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/introduction/index.html)
- [RobotPy `wpimath` Controllers](https://robotpy.readthedocs.io/en/stable/wpimath/index.html)

{{#authors lmaxwell24}}
