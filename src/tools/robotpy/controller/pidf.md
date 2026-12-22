# PIDF (PID + Feedforward)

## Why PID Alone Struggles Against Gravity & Speed

Imagine holding a heavy robot arm straight out horizontally. For a pure **PID** controller to output any voltage at all, there **must be error** (`e != 0`). That means the arm has to sag below the target before `kp` notices and pushes back!

**Feedforward (`F`)** solves this with simple physics: instead of waiting for error to appear, you calculate the voltage your mechanism *already needs* to spin at a target speed or hold against gravity, and let PID only clean up small leftover differences.

```mermaid
flowchart TD
    A[Desired Velocity / Angle] --> FF["Feedforward: Main Voltage Estimate"]
    A --> E[Error e]
    Y[Measured Sensor] --> E
    E --> PID["PID: Small Error Correction"]
    FF --> S["Total Volts to motor.set_voltage"]
    PID --> S
```

## The 3 WPILib Feedforward Classes

| Mechanism | WPILib Class | What Each Constant Means |
|---|---|---|
| **Flywheel / Drive** | `SimpleMotorFeedforwardMeters` | `ks`: voltage to overcome friction<br>`kv`: volts per unit/sec speed<br>`ka`: volts per unit/sec² accel |
| **Elevator** | `ElevatorFeedforward` | Same + `kg`: constant voltage to hold elevator against gravity |
| **Arm** | `ArmFeedforward` | Same + `kg`: holding voltage scaled by `cos(angle)` (max when horizontal, zero when straight up!) |

## RobotPy 2027 Example (`SimpleMotorFeedforwardMeters`)

```python
from commands2 import Subsystem
import wpilib
from wpimath import PIDController, SimpleMotorFeedforwardMeters


class Shooter(Subsystem):
    def __init__(self) -> None:
        super().__init__()
        self.motor = wpilib.PWMMotorController(2)
        self.encoder = wpilib.QuadratureEncoder(4, 5)
        self.encoder.set_distance_per_pulse(1.0 / 2048)

        # PID only corrects small error around the feedforward prediction
        self.pid = PIDController(kp=0.1, ki=0.0, kd=0.001)
        self.ff = SimpleMotorFeedforwardMeters(ks=0.2, kv=0.12, ka=0.01)
        self.target_rps = 0.0

    def set_speed(self, rps: float) -> None:
        self.target_rps = rps

    def periodic(self) -> None:
        current_rps = self.encoder.get_rate()
        ff_volts = self.ff.calculate(self.target_rps)
        pid_volts = self.pid.calculate(current_rps, self.target_rps)
        self.motor.set_voltage(ff_volts + pid_volts)
```

## Official Documentation

- [WPILib Feedforward Control](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/feedforward.html)
- [WPILib SysId Characterization](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/system-identification/introduction.html)

{{#authors lmaxwell24}}
