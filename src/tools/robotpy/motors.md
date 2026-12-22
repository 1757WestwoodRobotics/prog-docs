# Motor Controllers

## Why Do We Need a Motor Controller?

Your robot's computer (SystemCore / roboRIO) is a low-power brain—if you hooked a competition motor directly to it, the motor would draw 40+ amps and fry the board. Instead, the robot battery connects to a **motor controller** (like a CTRE `TalonFX` or REV `SparkMax`), and your Python code sends small digital instructions telling the controller how much power to send to the motor.

```mermaid
graph LR
    A[Python Code] -->|Digital Command via CAN / PWM| B[Motor Controller]
    Bat[12V Battery] -->|High Current Power| B
    B -->|Controlled Power| C[Physical Motor]
    C -->|Built-in Encoder / Current| B
    B -->|Sensor Feedback| A
```

### CAN vs. PWM Controllers

| Feature | CAN-based (`TalonFX`, `SparkMax`) | PWM-based (`PWMMotorController`) |
|---|---|---|
| **Wiring** | Daisy-chained yellow/green CAN wires | One 3-pin cable per motor |
| **Feedback** | Built-in position, velocity, current, temp | None (needs separate sensor) |
| **Onboard PID** | Runs closed-loop control at 1,000 Hz+ | None |
| **Best for** | Drivetrains, arms, elevators, shooters | Simple open-loop rollers or servos |

---

## Bite 1: Making One Motor Spin (Open-Loop)

To construct a Phoenix 6 `TalonFX` in RobotPy 2027, you give it two things: its **CAN ID** (the number assigned in Phoenix Tuner) and the **`CANBus`** it is plugged into (`CANBus(CANPort.CAN_S0)` for the built-in SystemCore bus, or `CANBus("canivore")` for a CANivore).

```python
from phoenix6 import CANBus
from phoenix6.controls import DutyCycleOut, VoltageOut
from phoenix6.hardware.talon_fx import TalonFX
from wpilib import CANPort

RIO_BUS = CANBus(CANPort.CAN_S0)
intake_motor = TalonFX(15, RIO_BUS)

# Option A: Percent output (-1.0 to 1.0)
intake_motor.set_control(DutyCycleOut(0.5))  # 50% power

# Option B: Voltage control (recommended!)
intake_motor.set_control(VoltageOut(6.0))    # Always applies 6 Volts
```

> **Why prefer `VoltageOut` over `DutyCycleOut`?**
> A fresh FRC battery sits around 12.8 V, while a heavily loaded battery sags to ~10.5 V. `DutyCycleOut(0.5)` gives 6.4 V on a fresh battery but only 5.25 V under load—so your shooter or intake slows down mid-match! `VoltageOut(6.0)` automatically compensates for battery voltage so behavior stays consistent.

For simple PWM motor controllers in WPILib 2027, use `wpilib.PWMMotorController`:

```python
import wpilib

roller = wpilib.PWMMotorController(0)
roller.set_throttle(0.5)   # 50% forward
roller.set_voltage(6.0)    # 6 Volts
```

---

## Bite 2: Protecting Motors & Mechanisms

Before spinning a real mechanism, configure **three safety settings** on your motor controller:

1. **Current Limits (`CurrentLimitsConfigs`):**
   *Why?* If a mechanism jams against a wall or another robot, a motor can draw 100+ amps—tripping breakers, burning windings, or causing a robot **brownout** (where the radio/computer reboots mid-match). Setting a 20–40 A supply current limit protects both the motor and the battery.
2. **Neutral Mode (`NeutralModeValue.BRAKE` vs. `COAST`):**
   *Why?* `BRAKE` resists motion when commanded to `0` (essential for arms, elevators, and swerve wheels so they don't drift); `COAST` lets the motor spin freely (useful for flywheels or pushing the robot around the pit).
3. **Motor Inversion (`InvertedValue`):**
   *Why?* Left and right motors on a mirrored mechanism face opposite directions—inverting one in config keeps "positive = forward/up" everywhere in your code.

```python
from phoenix6.configs import TalonFXConfiguration
from phoenix6.configs.talon_fx_configs import (
    CurrentLimitsConfigs,
    InvertedValue,
    NeutralModeValue,
)

config = TalonFXConfiguration()
config.motor_output.neutral_mode = NeutralModeValue.BRAKE
config.motor_output.inverted = InvertedValue.COUNTER_CLOCKWISE_POSITIVE
config.current_limits = (
    CurrentLimitsConfigs()
    .with_supply_current_limit(40)
    .with_supply_current_limit_enable(True)
)

# Software limits stop an arm/elevator from crashing past safe travel
config.software_limit_switch.forward_soft_limit_enable = True
config.software_limit_switch.forward_soft_limit_threshold = 25.0  # rotations
config.software_limit_switch.reverse_soft_limit_enable = True
config.software_limit_switch.reverse_soft_limit_threshold = 0.0

intake_motor.configurator.apply(config, 0.25)
```

---

## Bite 3: Closed-Loop Control (Velocity, Position & Motion Magic)

Open-loop voltage is like holding the gas pedal steady—going uphill slows you down, going downhill speeds you up. **Closed-loop control** reads the motor's built-in encoder 1,000+ times per second and automatically adjusts power to hit an exact speed or position:

- **`VelocityVoltage` / `VelocityTorqueCurrentFOC`**: Holds an exact speed (e.g., shooter flywheel or swerve drive wheel in rotations/sec).
- **`PositionVoltage`**: Moves to and holds an exact angle/position (e.g., swerve steering motor).
- **`MotionMagicVoltage`**: Moves to a target position while smoothly obeying maximum speed and acceleration limits (ideal for elevators and arms so they don't slam).

```python
from phoenix6.configs.talon_fx_configs import Slot0Configs
from phoenix6.controls import MotionMagicVoltage, VelocityVoltage

# Configure PID gains in Slot 0 + gear ratio so units are mechanism rotations
config.slot0 = Slot0Configs().with_k_p(0.1).with_k_i(0.0).with_k_d(0.0).with_k_v(0.12)
config.feedback.sensor_to_mechanism_ratio = 10.0  # 10 motor turns = 1 mechanism turn

config.motion_magic.motion_magic_cruise_velocity = 8.0   # mechanism RPS
config.motion_magic.motion_magic_acceleration = 16.0     # mechanism RPS^2
intake_motor.configurator.apply(config, 0.25)

# Pre-create request objects once in __init__ (reusing them avoids extra allocations every 20 ms)
vel_req = VelocityVoltage(0).with_slot(0)
magic_req = MotionMagicVoltage(0).with_slot(0)

# Later in periodic / commands:
intake_motor.set_control(vel_req.with_velocity(5.0))   # Spin at 5 mechanism RPS
intake_motor.set_control(magic_req.with_position(2.5)) # Smoothly move to 2.5 rotations
```

*(To understand how `kP`, `kI`, `kD`, and `kV` work, see the [Controllers](./controller/README.md) section.)*

---

## Bite 4: CAN Bus Reliability & "Bus Optimization" (Explained Simply)

When you look at Team 1757's competition code (`SwerveModuleIOCTRE`), you will see functions like `try_until_ok(...)`, `set_update_frequency_for_all(...)`, `optimize_bus_utilization()`, and `BaseStatusSignal.refresh_all(...)`. Here is **what they do and why they matter**, without the jargon:

### 1. Why `try_until_ok`?
When the robot first powers on, CAN devices take a fraction of a second to wake up, and a configuration packet can occasionally get dropped on the wire. If `configurator.apply()` fails silently once, your motor could run without current limits or inversion! Wrapping it in a retry helper (up to 5 tries) makes startup rock-solid:

```python
def try_until_ok(attempts: int, command, label: str = "") -> None:
    for _ in range(attempts):
        if command().is_ok():
            return
    print(f"[CAN Config] WARNING: {label} failed after {attempts} attempts")
```

### 2. What is "CAN Bus Optimization"? (The Walkie-Talkie Analogy)
Think of a CAN bus as a **single shared walkie-talkie channel** that every motor, CANcoder, and gyro shares.

By default, every Phoenix 6 motor constantly broadcasts **dozens** of status messages ("here is my temperature, my supply voltage, my rotor position, my fault flags...") many times per second—even if your code never reads them. With 16+ devices on one robot, all that chatter crowds the channel, causing delays and sensor timeouts.

We clean up the channel in **3 steps**:

1. **Pick only the signals you actually need** (`get_position()`, `get_velocity()`).
2. **Tell the device how often to send them** (`BaseStatusSignal.set_update_frequency_for_all(50, pos, vel)` — 50 Hz matches our 20 ms robot loop).
3. **Quiet everything else** with `motor.optimize_bus_utilization()`, then read your chosen signals together once per loop with `BaseStatusSignal.refresh_all(...)`.

```python
from phoenix6 import BaseStatusSignal

pos_signal = intake_motor.get_position()
vel_signal = intake_motor.get_velocity()

# Step 1 & 2: Only broadcast position and velocity at 50 Hz
BaseStatusSignal.set_update_frequency_for_all(50, pos_signal, vel_signal)
# Step 3: Quiet all other unused status messages from this motor
intake_motor.optimize_bus_utilization()

# Once per 20 ms loop: fetch latest values together
BaseStatusSignal.refresh_all([pos_signal, vel_signal])
if BaseStatusSignal.is_all_good(pos_signal, vel_signal):
    rotations = pos_signal.value
    rps = vel_signal.value
```

---

## Bite 5: Leader/Follower Motors & REV `SparkMax`

### Following Another Motor (Two Motors, One Mechanism)
When an elevator or shooter uses two motors mechanically linked together, make one the **leader** and the other a **follower** so they never fight each other:

```python
from phoenix6.controls import Follower
from phoenix6.signals import MotorAlignmentValue

leader = TalonFX(1, RIO_BUS)
follower = TalonFX(2, RIO_BUS)

# Use MotorAlignmentValue.OPPOSED if the follower is mounted facing the opposite direction
follower.set_control(Follower(leader.device_id, MotorAlignmentValue.ALIGNED))
```

### REV `SparkMax` (NEO / Vortex Motors)
If a mechanism uses a REV `SparkMax` instead of a `TalonFX`, `SparkMax` takes a `CANPort` first and applies all settings through a `SparkMaxConfig` object:

```python
from rev import (
    ClosedLoopSlot,
    PersistMode,
    ResetMode,
    SparkBase,
    SparkLowLevel,
    SparkMax,
    SparkMaxConfig,
)
from wpilib import CANPort

motor = SparkMax(CANPort.CAN_S0, 16, SparkLowLevel.MotorType.BRUSHLESS)
encoder = motor.get_encoder()
closed_loop = motor.get_closed_loop_controller()

spark_cfg = SparkMaxConfig()
(
    spark_cfg.set_idle_mode(SparkMaxConfig.IdleMode.BRAKE)
    .smart_current_limit(40)
    .voltage_compensation(12.0)
)
spark_cfg.closed_loop.pid(0.1, 0.0, 0.01)

motor.configure(
    spark_cfg,
    ResetMode.RESET_SAFE_PARAMETERS,
    PersistMode.PERSIST_PARAMETERS,
)

# Command 3000 RPM closed-loop velocity:
closed_loop.set_reference(3000, SparkBase.ControlType.kVelocity, ClosedLoopSlot.kSlot0)
```

### Checking Connection & Faults

```python
if not intake_motor.is_alive():
    print(f"Motor {intake_motor.device_id} is not responding!")

if intake_motor.get_fault_hardware().value:
    print("Hardware fault detected!")
```

## Official Documentation

- [CTRE Phoenix 6 Documentation (Python)](https://v6.docs.ctr-electronics.com/)
- [REVLib Documentation](https://docs.revrobotics.com/revlib)
- [WPILib Motor Controller Overview](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/motors/index.html)
- [RobotPy `wpilib` Reference](https://robotpy.readthedocs.io/en/stable/wpilib/index.html)

{{#authors lmaxwell24}}
