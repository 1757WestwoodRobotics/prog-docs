# Other Robot Hardware (Pneumatics, Servos, LEDs & Power)

## Why Do We Need Special Classes for Non-Motor Hardware?

Not everything on an FRC robot is a spinning wheel or arm. You also have **air cylinders** that pop out an intake, **servos** that release a latch, **LED strips** that tell drivers when a game piece is loaded, and a **power distribution hub** that tells you if your battery is about to brown out.

Each of these talks to the SystemCore over a specific port or bus:

```mermaid
graph LR
    SC["SystemCore (Python Code)"] -->|"CAN (CANPort.CAN_S0)"| PH["Pneumatics Hub (REV_PH / CTRE_PCM)"]
    SC -->|"CAN (CANPort.CAN_S0)"| PDH["PowerDistribution (PDH / PDP)"]
    SC -->|"CAN (CANPort.CAN_S0)"| CANdle["CTRE CANdle"]
    SC -->|SmartIO PWM| PWM["PWM Servo / AddressableLED"]
    PH -->|Compressed Air| Sol["Solenoid / DoubleSolenoid"]
```

---

## Bite 1: Pneumatics (`Solenoid`, `DoubleSolenoid` & `Compressor`)

### Why Use Pneumatics?
Pneumatic cylinders are lightweight, fast, and naturally hold their position without burning motor power—great for intakes, climbers, or latches that only need two positions (**in** or **out**).

In RobotPy 2027, pneumatic devices require **`CANPort`** (such as `CANPort.CAN_S0` for the SystemCore's built-in CAN bus) and **`PneumaticsModuleType`** (`REV_PH` or `CTRE_PCM`):

- **`Solenoid`**: Controls a single-acting valve (one air channel: `True` = pressurized, `False` = vented).
- **`DoubleSolenoid`**: Controls a double-acting valve (two air channels: `FORWARD`, `REVERSE`, or `OFF`).
- **`Compressor`**: Automatically pumps air into your tanks up to ~120 PSI when enabled.

```python
from wpilib import CANPort, Compressor, DoubleSolenoid, PneumaticsModuleType, Solenoid

# Compressor on default CAN ID (1 for REV PH, 0 for CTRE PCM)
compressor = Compressor(CANPort.CAN_S0, PneumaticsModuleType.REV_PH)
compressor.enable_digital()  # Automatically runs until the pressure switch trips

# Single-acting solenoid on channel 0
latch = Solenoid(CANPort.CAN_S0, PneumaticsModuleType.REV_PH, 0)
latch.set(True)   # Energize
latch.set(False)  # Vent

# Double-acting solenoid on forward channel 1, reverse channel 2
intake_deploy = DoubleSolenoid(CANPort.CAN_S0, PneumaticsModuleType.REV_PH, 1, 2)
intake_deploy.set(DoubleSolenoid.Value.FORWARD)  # Extend
intake_deploy.set(DoubleSolenoid.Value.REVERSE)  # Retract
intake_deploy.toggle()                           # Flip between FORWARD and REVERSE
```

> **Tip:** Always check `compressor.get_pressure()` (with an analog pressure sensor on a REV PH) or `compressor.get_pressure_switch_value()` before matches so you don't drive onto the field with empty tanks.

---

## Bite 2: PWM Servos (`wpilib.PWM` & `ExpansionHubServo`)

### Why Use a Servo?
A hobby **servo** is a tiny motor with built-in position control—perfect for lightweight jobs like tilting a camera, releasing a climber pin, or blocking a chute.

In RobotPy 2027 on SystemCore, the legacy `wpilib.Servo` class is gone. Instead, you drive a standard PWM servo directly through **`wpilib.PWM`** on a SmartIO channel using pulse widths in **microseconds**:
- **`1000` µs** = full reverse (0°)
- **`1500` µs** = center / neutral (90°)
- **`2000` µs** = full forward (180°)

*(Check your specific servo's datasheet—some wider-range servos use `500`–`2500` µs.)*

```python
import wpilib

class LatchServo:
    def __init__(self, channel: int) -> None:
        self._pwm = wpilib.PWM(channel)

    def set_angle(self, degrees: float) -> None:
        # Clamp to 0..180 degrees and map to 1000..2000 microseconds
        clamped = max(0.0, min(180.0, degrees))
        pulse_us = int(1000 + (clamped / 180.0) * 1000)
        self._pwm.set_pulse_time(pulse_us)

    def release(self) -> None:
        self._pwm.set_disabled()
```

If your servo is plugged into a **REV Expansion Hub** over USB rather than a SystemCore SmartIO port, use `wpilib.ExpansionHubServo(usb_id, channel)` instead—it still provides `.set_angle(degrees)` and `.set_position(0.0..1.0)`.

---

## Bite 3: Status Lights (`AddressableLED` & CTRE `CANdle`)

### Why Put LEDs on a Robot?
During a noisy match, your drivers are 50 feet away and your human player is across the field. **Status LEDs** give instant visual feedback without anyone looking at a laptop:
- **Solid green** = game piece loaded and ready to score
- **Blinking yellow** = vision target locked
- **Solid red / strobe** = brownout warning or subsystem fault

### Option A: WPILib `AddressableLED` (SmartIO PWM)
In RobotPy 2027, `AddressableLED` pairs with `AddressableLEDBuffer` and `LEDPattern` (which handles solid colors, rainbows, blinking, and breathing for you). Notice `wpiutil.Color` uses `ALL_CAPS` color constants (`Color.GREEN`, `Color.RED`, `Color.GOLD`).

```python
import wpilib
from wpiutil import Color

NUM_LEDS = 30

class StatusLEDs:
    def __init__(self, pwm_channel: int) -> None:
        self._led = wpilib.AddressableLED(pwm_channel)
        self._led.set_length(NUM_LEDS)
        self._buffer = wpilib.AddressableLEDBuffer(NUM_LEDS)

        # Pre-build reusable patterns
        self._ready_pattern = wpilib.LEDPattern.solid(Color.GREEN)
        self._warning_pattern = wpilib.LEDPattern.solid(Color.RED).blink(0.25)
        self._idle_pattern = wpilib.LEDPattern.rainbow(255, 128)

    def show_ready(self) -> None:
        self._ready_pattern.apply_to(self._buffer)
        self._led.set_data(self._buffer)

    def show_warning(self) -> None:
        # Call periodically so blink() updates over time
        self._warning_pattern.apply_to(self._buffer)
        self._led.set_data(self._buffer)

    def show_idle(self) -> None:
        self._idle_pattern.apply_to(self._buffer)
        self._led.set_data(self._buffer)
```

### Option B: CTRE `CANdle` (CAN Bus)
If your team uses a **CTRE CANdle**, it connects over CAN (`CANBus(CANPort.CAN_S0)`) and runs animations directly on the device using `phoenix6.controls`:

```python
from phoenix6 import CANBus
from phoenix6.controls import RainbowAnimation, SolidColor, StrobeAnimation
from phoenix6.hardware import CANdle
from phoenix6.signals import RGBWColor
from wpilib import CANPort

candle = CANdle(20, CANBus(CANPort.CAN_S0))

# LEDs 0..7 are built onto the CANdle; 8+ are an external strip
candle.set_control(SolidColor(0, 29, RGBWColor(0, 255, 0)))          # Solid green
candle.set_control(StrobeAnimation(0, 29, color=RGBWColor(255, 0, 0)))  # Red strobe
candle.set_control(RainbowAnimation(0, 29))                          # Rainbow
```

---

## Bite 4: Power & Brownout Monitoring (`PowerDistribution` & `RobotController`)

### Why Monitor Power?
If too many motors pull heavy current at once, battery voltage can drop below **~6.8 V** and trigger a **brownout**—the SystemCore cuts motor outputs to keep the radio and computer alive. Monitoring `PowerDistribution` and `RobotController` lets you spot failing batteries, jammed mechanisms, and blown breakers before they cost you a match.

Construct `PowerDistribution(CANPort.CAN_S0)` to auto-detect a REV PDH (CAN ID 1) or CTRE PDP (CAN ID 0):

```python
from wpilib import CANPort, PowerDistribution, RobotController
from wpiutil import Alert

pdh = PowerDistribution(CANPort.CAN_S0)
low_battery_alert = Alert("Power", "Battery voltage low!", Alert.Level.HIGH)
brownout_alert = Alert("Power", "Robot browned out!", Alert.Level.HIGH)

def check_power_health() -> dict[str, float]:
    voltage = pdh.get_voltage()
    total_current = pdh.get_total_current()
    intake_current = pdh.get_current(4)  # Current on PDH channel 4 (Amps)

    low_battery_alert.set(voltage < 11.0)
    brownout_alert.set(RobotController.is_browned_out())

    return {
        "battery_v": RobotController.get_battery_voltage(),
        "pdh_voltage_v": voltage,
        "total_current_a": total_current,
        "intake_current_a": intake_current,
        "brownout_count": float(RobotController.get_brownout_count()),
    }
```

> **Tip:** Log `check_power_health()` with PyKit (`Logger.record_output(...)`) every cycle so you can inspect voltage dips and current spikes in AdvantageScope after every match!

---

## Further Reading

- [WPILib Pneumatics Overview](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/pneumatics/pneumatics.html)
- [WPILib Addressable LEDs](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/misc/addressable-leds.html)
- [WPILib Power Distribution](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/misc/power-distribution.html)
- [Phoenix 6 CANdle API](https://v6.docs.ctr-electronics.com/en/stable/docs/api-reference/device-specific/candle/index.html)

{{#authors lmaxwell24}}
