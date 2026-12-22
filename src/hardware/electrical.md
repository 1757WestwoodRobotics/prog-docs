# Electrical & CAN Bus Basics

If you are a programmer, you might wonder why you need to know how the robot is wired. When a robot stops moving mid-match, twitches unpredictably, or drops off the field network, **hardware and wiring problems look like software bugs**. Knowing how power and data flow through the robot lets you read logs, spot hardware faults in seconds, and tell the electrical subteam *which* wire or device is failing instead of guessing.

---

## The Big Picture: Power vs. Data

Every FRC robot has two parallel networks:

1. **Power (Thick red/black wires):** Carries 12V electrical energy from the battery to the computers, radio, and motors.
2. **Data (Twisted yellow/green CAN wires & Ethernet):** Carries commands *to* devices and sensor telemetry *back* to your code.

```mermaid
flowchart TD
    BAT["12V Battery"] -->|"120A Main Breaker"| PDH["Power Distribution Hub (PDH)"]

    PDH -->|"12V Protected Power"| RIO["SystemCore / roboRIO"]
    PDH -->|"12V Power"| RADIO["Robot Radio (Ethernet + Wi-Fi)"]
    PDH -->|"40A Breakers"| MC1["Motor Controllers (TalonFX / SparkMax)"]
    PDH -->|"12V Power"| CANV["CANivore (USB-to-CAN-FD)"]

    RIO <-->|"CAN Bus (CANPort.CAN_S0)"| MC1
    RIO <-->|"CAN Bus"| PDH
    RIO <-->|"USB"| CANV
    RIO <-->|"Ethernet"| RADIO
    CANV <-->|"CAN FD Bus"| MC2["High-Rate Swerve Motors & CANcoders"]
```

---

## Bite 1: Power Flow — Battery to SystemCore and Radio

### Step 1: Battery and Main Breaker
Everything starts at the **12V lead-acid battery**. It connects directly to the **120A Main Breaker**, which is the robot's master on/off switch and protects the robot from catastrophic short circuits.

### Step 2: Power Distribution Hub (PDH)
From the main breaker, power enters the **PDH** (REV Power Distribution Hub, or the older CTRE PDP). Think of the PDH as the robot's circuit breaker panel:
- **High-current channels (40A breakers):** Feed drivetrain and mechanism motor controllers.
- **Low-current channels (10A–20A breakers) & dedicated outputs:** Feed the **SystemCore / roboRIO**, the **Radio Power Module**, and sensors or pneumatics.

### Why Programmers Care
The PDH measures **battery voltage** and **current draw (amps) on every single channel**. In RobotPy 2027 with PyKit, `LoggedPowerDistribution` records all of this automatically so you can inspect which mechanism drew too much power after a match.

---

## Bite 2: Data Flow — CAN Bus, SystemCore, and CANivore

### What Is a CAN Bus?
**CAN (Controller Area Network)** is a two-wire (**yellow = CAN High**, **green = CAN Low**) daisy-chain network. Instead of running separate signal wires from the brain to every motor, all devices share the same twisted pair of wires.

Every device on a CAN bus has a **CAN ID** (an integer from `0` to `62`, plus `0` or `1` typically used for the PDH). When your code commands motor `#5` to spin, that message goes out onto the shared bus, and only device `#5` acts on it.

> [!IMPORTANT]
> A CAN bus must be terminated at both ends (120Ω resistors—usually built into the SystemCore/roboRIO at one end and the PDH at the other) and wired as a single daisy chain, not a star.

### SystemCore CAN Ports vs. CANivore
- **SystemCore (`CANPort`):** On 2027 SystemCore hardware, there are dedicated onboard CAN ports (such as `CANPort.CAN_S0`) instead of a single unnamed bus. You pass the port explicitly when creating devices in code.
- **CANivore:** A USB-to-CAN-FD adapter that creates a separate, higher-bandwidth CAN FD bus. Teams commonly put swerve drive motors and `CANcoder` sensors on a named CANivore bus (e.g., `"canivore"`) so high-rate odometry traffic does not crowd the main bus.

### Valid RobotPy 2027 Example
Here is how you reference SystemCore CAN ports, a CANivore bus, and the PDH in RobotPy 2027:

```python
from phoenix6 import CANBus
from phoenix6.hardware import TalonFX
from wpilib import CANPort, PowerDistribution
from pykit.inputs import LoggedPowerDistribution

# Constants (ALL_CAPS)
SHOOTER_CAN_ID = 10
DRIVE_FRONT_LEFT_CAN_ID = 1
CANIVORE_NAME = "canivore"

# 1. Motor on SystemCore's onboard CAN port (CAN_S0)
shooter_motor = TalonFX(SHOOTER_CAN_ID, CANBus(CANPort.CAN_S0))

# 2. Motor on a named CANivore bus
drive_motor = TalonFX(DRIVE_FRONT_LEFT_CAN_ID, CANBus(CANIVORE_NAME))

# 3. PDH telemetry logging with PyKit on CAN_S0
power_dist = LoggedPowerDistribution(
    bus_id=CANPort.CAN_S0,
    module_id=1,
    module_type=PowerDistribution.ModuleType.REV,
)
```

---

## Bite 3: How Hardware Failures Show Up in Software & Logs

When something goes wrong electrically, you will see specific fingerprints in the Driver Station, console output, and your `.wpilog` files.

### 1. CAN ID Conflicts
**What happened:** Two devices on the same CAN bus were flashed with the same CAN ID (for example, two `TalonFX` controllers both set to ID `5`).

**How it shows up:**
- Both motors try to respond to the same commands, or one motor's configuration overwrites the other's.
- In Phoenix Tuner X or the SystemCore diagnostics page, devices flicker, fail to apply configs, or report duplicate/conflicting IDs.
- **Fix:** Give every device on a given bus a unique CAN ID and document all IDs in your robot's `constants/` module.

### 2. Loose CAN Wires or Unpowered Devices
**What happened:** A yellow/green CAN wire slipped out of a Wago/connector, or a motor controller lost 12V power. Because CAN is a daisy chain, a break in the middle disconnects *every* device downstream of that break.

**How it shows up in software/logs:**
- Motor controllers and sensors stop sending status frames. In Phoenix 6, `BaseStatusSignal` calls report stale data or non-OK `StatusCode` values (such as CAN receive/transmit timeouts).
- Bus utilization or CAN error counters spike in logs and Phoenix Tuner X.
- If your subsystem monitors device health, a `wpiutil.Alert` fires on the dashboard.

### 3. Brownouts (Voltage Sag)
**What happened:** Battery voltage dropped below the controller's brownout threshold (around **6.8V** on SystemCore/roboRIO). This usually happens when multiple high-power motors stall or accelerate hard at the same time on a weak or drained battery.

**How it shows up in software/logs:**
- The robot briefly freezes: WPILib disables all PWM and CAN motor outputs to keep the SystemCore/roboRIO and radio alive until voltage recovers.
- If voltage drops even lower, the radio can reboot, causing a complete Driver Station disconnect for 15–30 seconds.
- **In PyKit `.wpilog` files:**
  - `SystemStats/BatteryVoltage` dips sharply below `7.0 V`.
  - `SystemStats/Faults/Brownout` flips to `True`.
  - `PowerDistribution/ChannelCurrent` shows which PDH channel spiked right before the dip.

---

## Bite 4: Raising Software Alerts for Electrical Issues

In RobotPy 2027, `SmartDashboard` is gone—use `wpiutil.Alert` (which PyKit logs automatically via `AlertLogger`) to warn the drive team when battery voltage is dangerously low or a device disconnects:

```python
from wpilib import RobotController
from wpiutil import Alert

LOW_BATTERY_VOLTAGE = 11.5

low_battery_alert = Alert(
    "Electrical",
    "Battery voltage is low! Swap battery before match.",
    Alert.Level.MEDIUM,
)
brownout_alert = Alert(
    "Electrical",
    "Robot is browning out! Reduce current draw.",
    Alert.Level.HIGH,
)


def check_power_health() -> None:
    """Updates dashboard alerts based on live battery voltage and brownout state."""
    voltage = RobotController.get_battery_voltage()
    low_battery_alert.set(voltage < LOW_BATTERY_VOLTAGE)
    brownout_alert.set(RobotController.is_browned_out())
```

### Quick Debugging Checklist
1. **No comms at all?** Check the main breaker, battery Anderson connector, radio power, and Ethernet cable.
2. **One mechanism dead, others work?** Check its PDH breaker LED (red/off = tripped or unplugged) and inspect the CAN daisy chain up to that controller.
3. **Random mid-match pauses?** Open the `.wpilog` in AdvantageScope and plot `SystemStats/BatteryVoltage` alongside `SystemStats/Faults/Brownout` and `PowerDistribution/TotalCurrent`.

---

## Official Documentation
- [WPILib Robot Wiring & Electrical System](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/how-to-wire-a-robot.html)
- [WPILib CAN Wiring & Diagnostics](https://docs.wpilib.org/en/stable/docs/hardware/hardware-basics/can-wiring-basics.html)
- [WPILib Brownout Protection](https://docs.wpilib.org/en/stable/docs/software/roborio-info/roborio-brownouts.html)
- [CTRE Phoenix 6 CANivore & CAN Bus Guide](https://v6.docs.ctr-electronics.com/en/stable/docs/canivore/index.html)
- [RobotPy Documentation](https://robotpy.readthedocs.io/)

{{#authors lmaxwell24}}
