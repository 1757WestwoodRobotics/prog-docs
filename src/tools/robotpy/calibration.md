# Pit Calibration & SysId Tuning

## Why Calibrate on Blocks Before Driving?

Putting fresh robot code on the carpet before checking signs, offsets, and gains is the fastest way to break a gearbox or strip a belt:

- **Inverted motor or encoder:** Closed-loop PID pushes **away** from the target instead of toward it, slamming the mechanism at full 12 V into a hard stop.
- **Uncalibrated swerve `CANcoder`:** One wheel points 90° sideways at boot, fighting the other three modules and chewing up tread.
- **Guessed feedforward (`ks`, `kv`) and `kp`:** Without measuring real friction and speed-per-volt, mechanisms lag when the battery drops or oscillate violently.

A 10-minute pit calibration workflow catches every one of these issues **while the robot is safely lifted on blocks**.

```mermaid
flowchart LR
    A["Step 1: Robot on Blocks"] --> B["Step 2: Verify Motor & Encoder Signs"]
    B --> C["Step 3: Zero Swerve CANcoders"]
    C --> D["Step 4: Run Step-Voltage / SysId Log"]
    D --> E["Step 5: Read ks, kv, kp in AdvantageScope"]
```

---

## Bite 1: Safely Verifying Motor & Encoder Directions on Blocks

Before running any autonomous path or PID controller, confirm that **positive voltage produces positive motion** and **positive motion makes the encoder count positive**.

### Safety Checklist First

1. **Lift the robot onto sturdy blocks** (or prop the mechanism) so all wheels and moving parts spin freely with zero contact with the floor or frame.
2. **Keep one hand on the Driver Station `Spacebar` (Disable)** and `Enter` (E-Stop) at all times.
3. **Test at low voltage first** (`1.0 V – 2.0 V` or `10%` duty cycle)—never start at `12 V`.

### Check Sign Agreement

Follow FRC standard positive directions:
- **Drivetrain:** Positive drive = robot moves **forward** (`+X`); positive steer = wheel turns **counter-clockwise (CCW)** when viewed from above.
- **Elevator / Arm:** Positive = **up / away** from the home hard stop.
- **Flywheel / Intake:** Positive = **intaking or shooting** in the intended game-piece direction.

You can test each motor in **Phoenix Tuner X** (open the device's **Control** tab and command `0.10` duty cycle) or with a temporary low-voltage test binding, while watching **AdvantageScope's Line Graph** (or Phoenix Tuner X's **Plotter**):

```python
from phoenix6.configs import TalonFXConfiguration
from phoenix6.signals import InvertedValue
from pykit.logger import Logger

# In your *IOTalonFX __init__ (RobotPy 2027 / Phoenix 6):
config = TalonFXConfiguration()
config.motor_output.inverted = (
    InvertedValue.COUNTER_CLOCKWISE_POSITIVE
    if is_ccw_positive
    else InvertedValue.CLOCKWISE_POSITIVE
)
self.motor.configurator.apply(config, 0.25)
```

Log both the commanded voltage and the measured position/velocity so you can verify sign agreement in AdvantageScope:

```python
# Inside update_inputs():
Logger.record_output("Shooter/AppliedVolts", self.motor.get_motor_voltage().value)
Logger.record_output("Shooter/VelocityRPS", self.motor.get_velocity().value)
```

> **What to look for on the Line Graph:** When `AppliedVolts` is positive (`+1.5 V`), `VelocityRPS` **must** be positive and `Position` **must** climb upward.
> - Motor spins the wrong way? Flip `InvertedValue` (`COUNTER_CLOCKWISE_POSITIVE` ↔ `CLOCKWISE_POSITIVE`).
> - Motor spins the right way, but an external sensor (`CANcoder`) counts negative? Invert `sensor_direction` on the sensor—never leave a sign mismatch between motor and sensor.

---

## Bite 2: Zeroing Swerve `CANcoder` `magnet_offset`

Integrated `TalonFX` encoders are **relative**—they reset to `0` every time the robot boots. Each swerve module uses a magnetic **`CANcoder`** to remember its true wheel angle across power cycles, and seeds the steer motor from that `CANcoder` at startup.

### Step 1: Mechanically Align All 4 Wheels

1. With the robot on blocks, power off or disable the robot so steer motors spin freely.
2. Point all four wheels **straight forward (`+X`)** using a straightedge or aluminum bar pressed flat against the wheel sidebars.
3. Make sure all four **bevel gears face the exact same direction** (for example, all facing left) so positive drive voltage moves all four wheels forward.

### Step 2: Measure & Save `magnet_offset`

Open **Phoenix Tuner X** and select each `CANcoder` (`FL`, `FR`, `BL`, `BR`):

1. Temporarily set `MagnetOffset` to `0.0` (or note the current `AbsolutePosition` if already zeroed).
2. Read the reported **`AbsolutePosition`** in **rotations** (range `-0.5` to `+0.5`).
3. Record that offset in your constants file (e.g., `constants/swerve.py`) so your code **always re-applies the offset** even if a `CANcoder` is replaced mid-competition:

```python
# constants/swerve.py
FL_ENCODER_OFFSET = 0.142  # rotations read when wheel is pointed straight forward
```

In `SwerveModuleIOTalonFX`, negate that measured reading into `magnet_offset` and set `absolute_sensor_discontinuity_point = 0.5` so angles wrap cleanly in `[-0.5, 0.5)`:

```python
from phoenix6.configs import CANcoderConfiguration

cancoder_config = CANcoderConfiguration()
cancoder_config.magnet_sensor.magnet_offset = -FL_ENCODER_OFFSET
cancoder_config.magnet_sensor.absolute_sensor_discontinuity_point = 0.5
self.swerve_encoder.configurator.apply(cancoder_config, 0.25)

# Seed the TalonFX steer motor from the zeroed CANcoder at boot:
self.steer_motor.set_position(self.swerve_encoder.get_position().value, 0.25)
```

> **Verify in AdvantageScope:** Re-deploy, open the **Swerve** tab, and drag in `drive/swerve/actual` (`SwerveModuleVelocity` tuple). All four wheel arrows should point straight up (`0°`) when aligned, and rotate **counter-clockwise** when you steer left. See [AdvantageScope](./ascope.md) for tab setup.

---

## Bite 3: Collecting Step-Voltage or SysId Logs

Once signs and offsets are verified, collect a characterization log on blocks (for flywheels/steer/turrets) or on open floor space (for drivetrain drive motors).

### Option A: Automated `SysIdRoutine` (Recommended)

WPILib's `commands2.sysid.SysIdRoutine` runs four standardized tests in sequence:
1. **Quasistatic Forward / Reverse:** Slowly ramps voltage (`0 V` upward) to measure friction (`ks`) and velocity (`kv`).
2. **Dynamic Forward / Reverse:** Jumps to a fixed step voltage (e.g., `6 V` or `8 V`) to measure acceleration (`ka`).

```python
from commands2 import Command, Subsystem, cmd
from commands2.sysid import SysIdRoutine
from pykit.logger import Logger
from wpilib.sysid import State


def make_sysid_command(subsystem: Subsystem, set_volts) -> Command:
    def log_state(state: State) -> None:
        state_name = {
            State.QUASISTATIC_FORWARD: "quasistatic-forward",
            State.QUASISTATIC_REVERSE: "quasistatic-reverse",
            State.DYNAMIC_FORWARD: "dynamic-forward",
            State.DYNAMIC_REVERSE: "dynamic-reverse",
            State.NONE: "none",
        }[state]
        Logger.record_output("Shooter/SysIdState", state_name)

    routine = SysIdRoutine(
        SysIdRoutine.Config(
            rampRate=1.0,    # V/s for quasistatic ramp
            stepVoltage=7.0, # V for dynamic step
            timeout=10.0,
            recordState=log_state,
        ),
        SysIdRoutine.Mechanism(set_volts, lambda _: None, subsystem),
    )

    return cmd.sequence(
        routine.quasistatic(SysIdRoutine.Direction.FORWARD),
        routine.quasistatic(SysIdRoutine.Direction.REVERSE),
        routine.dynamic(SysIdRoutine.Direction.FORWARD),
        routine.dynamic(SysIdRoutine.Direction.REVERSE),
    )
```

> **Tip:** For mechanisms with hard stops (like a hood or turret), add `.until(...)` limits to each phase so `SysIdRoutine` stops well before hitting the end of travel.

### Option B: Quick Step-Voltage Test

If you just need a fast sanity check in the pit, bind a button to apply a constant `6.0 V` step for 2 seconds (`set_volts(6.0)`) while PyKit records `AppliedVolts` and `Velocity` to `.wpilog`.

---

## Bite 4: Reading `ks`, `kv`, and `kp` in AdvantageScope

Open your `.wpilog` file in **AdvantageScope** (`File -> Open Log...`) and switch to the **Line Graph** tab. Drag `AppliedVolts`, `Position`, and `Velocity` onto the graph.

### 1. Read `ks` (Static Friction)
Zoom into the start of the **quasistatic ramp** (`0 V` slowly increasing):
- Find the exact timestamp where `Velocity` first breaks away from `0.0` and starts moving consistently.
- Hover over `AppliedVolts` at that timestamp—that voltage is **`ks`** (commonly `0.15 V – 0.40 V`).

### 2. Read `kv` (Velocity Feedforward)
Zoom into the flat plateau of a **dynamic step** (where `AppliedVolts` is constant, e.g., `7.0 V`, and `Velocity` has leveled off):
- Read `SteadyStateVelocity` (in `rot/s` or `m/s`, matching your controller units).
- Calculate:

```text
kv = (AppliedVolts - ks) / SteadyStateVelocity
```

For example, if `7.0 V` spins a flywheel at `56.0 rot/s` with `ks = 0.28 V`:
`kv = (7.0 - 0.28) / 56.0 = 0.12 V / (rot/s)`.

### 3. Verify & Tune `kp` (Feedback Gain)
Plug `ks` and `kv` into `SimpleMotorFeedforwardMeters` (or `TalonFX` `Slot0Configs`) alongside a small `PIDController(kp=..., ki=0.0, kd=0.0)`, then command a step setpoint (e.g., `0 -> 50 rot/s`) and plot **`TargetVelocity`** vs **`ActualVelocity`** on the same AdvantageScope axis:

- **Actual curve sits consistently below Target:** Increase `kp` slightly (or re-check `kv`).
- **Actual curve overshoots and oscillates:** Reduce `kp` by ~25% (or add a tiny `kd`).
- **Want an automated least-squares fit (`ks`, `kv`, `ka`, `kp`)?** Load the exact same `.wpilog` containing `SysIdState` into WPILib's **SysId** desktop tool to compute optimal gains directly.

---

## Official Docs & Next Steps

- [WPILib System Identification (SysId)](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/system-identification/introduction.html)
- [Phoenix 6 CANcoder & Magnet Offset Docs](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/cancoder/index.html)
- [AdvantageScope Documentation](https://docs.advantagescope.org/)
- Related pages: [AdvantageScope](./ascope.md), [Feedforward (PIDF)](./controller/pidf.md), [Motors & TalonFX](./motors.md)

{{#authors lmaxwell24}}
