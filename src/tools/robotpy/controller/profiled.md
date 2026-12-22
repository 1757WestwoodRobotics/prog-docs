# Trapezoidal Profiled PID Controller

## Why Do We Need Motion Profiling?

Imagine an elevator at `0.0 m` and you suddenly set the PID goal to `1.5 m`. A regular PID controller sees a huge `1.5 m` error and slams full voltage instantly—jerking the chain, tipping the robot, and overshooting at the top.

A **Trapezoidal Profiled PID** controller (`ProfiledPIDController`) avoids sudden jumps by generating a smooth intermediate setpoint every 20 ms that obeys your mechanism's safe **max velocity** and **max acceleration**:
1. **Accelerate** smoothly up to `max_velocity`.
2. **Cruise** at `max_velocity`.
3. **Decelerate** smoothly to `0` right as it reaches the goal.

*(Graphing velocity vs. time makes a trapezoid shape—hence the name!)*

## RobotPy 2027 Example (`ProfiledPIDController` + `ArmFeedforward`)

```python
from commands2 import Subsystem
import wpilib
from wpimath import (
    ArmFeedforward,
    ProfiledPIDController,
    TrapezoidProfileConstraints,
)


class ArmSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.set_name(type(self).__name__)

        self.motor = wpilib.PWMMotorController(3)
        self.encoder = wpilib.QuadratureEncoder(0, 1)
        self.encoder.set_distance_per_pulse(1.0 / 2048)

        constraints = TrapezoidProfileConstraints(
            max_velocity=2.0,      # rad/s
            max_acceleration=4.0,  # rad/s^2
        )
        self.pid = ProfiledPIDController(
            kp=2.0, ki=0.0, kd=0.2, constraints=constraints
        )
        self.pid.set_tolerance(0.05)

        self.feedforward = ArmFeedforward(s=0.2, g=0.4, v=1.2, a=0.05)

    def set_angle(self, angle_rad: float) -> None:
        self.pid.set_goal(angle_rad)

    def periodic(self) -> None:
        current_angle = self.encoder.get_distance()
        pid_volts = self.pid.calculate(current_angle)
        setpoint = self.pid.get_setpoint()
        ff_volts = self.feedforward.calculate(setpoint.position, setpoint.velocity)
        self.motor.set_voltage(pid_volts + ff_volts)

    def at_goal(self) -> bool:
        return self.pid.at_goal()
```

> **Competition Tip:** If your mechanism uses a CTRE `TalonFX`, Phoenix 6's onboard **Motion Magic** (`MotionMagicVoltage`) does this exact same profiling directly on the motor controller at 1,000 Hz! See [Motor Controllers](../motors.md).

## Official Documentation

- [WPILib ProfiledPIDController](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/profiled-pidcontroller.html)
- [WPILib Trapezoidal Profiles](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/trapezoidal-profiles.html)

{{#authors lmaxwell24}}
