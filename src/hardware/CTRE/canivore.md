# CANivore

The **CANivore** is a USB-to-CAN-FD adapter that adds a dedicated, high-bandwidth CAN network to your robot. Why use one? When you have a swerve drive (8+ motors and 4 encoders) plus a gyro all publishing telemetry at high rates, a standard CAN 2.0 bus can get congested. Moving those devices onto a CANivore gives you faster updates and isolates critical drive hardware from other bus traffic.

## Bite 1: Why CANivore?
- **Higher bandwidth (CAN FD):** Supports higher data rates and larger frames for fast control loops.
- **Bus isolation:** Keeps drivetrain traffic separate from other mechanisms.
- **Fewer bus errors:** Cleaner signal timing under heavy match loads.

## Bite 2: Wiring and Naming
1. Connect the CANivore to your SystemCore or RoboRIO via USB.
2. Daisy-chain your CAN FD devices (such as `TalonFX`, `CANcoder`, and `Pigeon2`) to the CANivore's CAN port, with proper 120-ohm termination at the end of the bus.
3. Open **Phoenix Tuner X**, give the CANivore a clear name (for example, `"canivore"`), and use that exact string in your code.

## Bite 3: Usage in RobotPy 2027

In Phoenix 6, pass a `phoenix6.CANBus` object to each device. Use the CANivore's Tuner name for devices on the CANivore, and `CANPort.CAN_S0` for devices on the main SystemCore CAN bus:

```python
from phoenix6 import CANBus
from phoenix6.hardware import TalonFX
from wpilib import CANPort

CANIVORE_BUS_NAME = "canivore"

# Device on the CANivore CAN FD bus
drive_motor = TalonFX(1, CANBus(CANIVORE_BUS_NAME))

# Device on the SystemCore main CAN bus
intake_motor = TalonFX(2, CANBus(CANPort.CAN_S0))
```

## Diagnostics
- Use **Phoenix Tuner X** to verify all devices appear under the CANivore bus
- Monitor bus utilization and error counters while driving
- Keep firmware versions consistent across the CANivore and all connected devices

## Official Documentation
- [Phoenix 6 CANivore Overview](https://v6.docs.ctr-electronics.com/en/stable/docs/canivore/canivore-intro.html)

{{#authors lmaxwell24}}
