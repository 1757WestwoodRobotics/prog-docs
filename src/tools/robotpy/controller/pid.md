# PID Control

## Why Do We Need PID Instead of Bang-Bang?

Bang-bang slams full power all the way to the target—great for a spinning wheel, terrible for positioning an arm or turning a robot to an angle (it will overshoot and bounce forever).

A **PID** controller fixes this by computing a smooth output from three terms based on error `e = setpoint - measurement`:

- **P (Proportional — `kp * e`):** *"How far away am I right now?"* Pushes hard when far, gently when close. Too much `kp` makes the robot overshoot and oscillate.
- **D (Derivative — `kd * de/dt`):** *"How fast am I approaching?"* Acts like a shock absorber/brake as you approach the target so you don't overshoot. Too much `kd` reacts to sensor noise and makes motors buzz.
- **I (Integral — `ki * sum(e)`):** *"Have I been stuck slightly short for a while?"* Builds up extra push to fix tiny steady-state errors. Almost always start with `ki = 0`—and for gravity/friction, use [Feedforward (PIDF)](./pidf.md) instead!

```mermaid
flowchart TD
    A[Setpoint r] --> E[Error e = r - y]
    Y[Sensor y] --> E
    E --> P["P: Push toward target"]
    E --> D["D: Brake before overshooting"]
    E --> I["I: Nudge out small steady error"]
    P --> S[Sum Output]
    D --> S
    I --> S
```

## Practical FRC Tuning Order (Always Do This in Order!)

1. **Start with `kp` small, `ki = 0`, `kd = 0`:** Increase `kp` slowly until the mechanism responds briskly with slight overshoot/oscillation, then back down ~30%.
2. **Add `kd`:** Increase `kd` until overshoot disappears and it settles cleanly.
3. **Add `ki` only if needed:** If friction leaves it consistently 1–2° short, add a tiny `ki` with `set_integrator_range(...)` so `I` doesn't wind up out of control.

## RobotPy 2027 Example (`wpimath.PIDController`)

```python
import math
from commands2 import Subsystem
import wpilib
from wpimath import PIDController


class TurretSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.motor = wpilib.PWMMotorController(0)
        self.encoder = wpilib.QuadratureEncoder(0, 1)
        self.encoder.set_distance_per_pulse(math.tau / 2048)  # radians per pulse

        self.pid = PIDController(kp=0.5, ki=0.0, kd=0.02)
        self.pid.set_tolerance(0.03)  # ~1.7 degrees
        # Essential for angles! Tells PID that +pi and -pi are the same point:
        self.pid.enable_continuous_input(-math.pi, math.pi)
        self.target_rad = 0.0

    def periodic(self) -> None:
        output = self.pid.calculate(self.encoder.get_distance(), self.target_rad)
        self.motor.set_throttle(max(-0.8, min(0.8, output)))

    def at_goal(self) -> bool:
        return self.pid.at_setpoint()
```

> **Why `enable_continuous_input(-math.pi, math.pi)`?**
> Without it, rotating from `+175°` to `-175°` would spin the turret `350°` the long way around instead of taking the `10°` shortcut across `180°`!

## Official Documentation

- [WPILib PID Controller Guide](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html)
- [PIDF (PID + Feedforward)](./pidf.md)

{{#authors lmaxwell24}}
