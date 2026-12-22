# CTRE (Phoenix 6)

Cross The Road Electronics (CTRE) builds FRC motor controllers and sensors with onboard processing. Why does that matter? Instead of waiting for your robot's 50Hz main loop, CTRE devices run PID and motion profiles directly on the hardware at **1000Hz+**, giving you tighter control and lower latency.

In RobotPy 2027, CTRE devices use the **Phoenix 6** library (`phoenix6`) with `snake_case` APIs and explicit `CANBus` objects.

## System Architecture

```mermaid
graph TD
    A["SystemCore / RoboRIO"] --> B[CAN Bus]
    B --> C["Talon FX (Kraken X60)"]
    B --> D[CANcoder]
    B --> E["Pigeon 2.0"]

    subgraph Optional
      J[CANivore CAN FD]
    end

    J -. USB .- A
    J --> B

    C --> C1[Onboard PID]
    C --> C2[Motion Magic]
    D --> D1[Absolute Position]

    style J fill:#ff5722
    style C fill:#4caf50
```

## Bite 1: Phoenix Tuner X
**Phoenix Tuner X** is your diagnostic and configuration hub:
- Assign unique CAN IDs and friendly names to every device
- Update device firmware so all hardware matches your `phoenix6` library version
- Inspect live status signals, bus utilization, and self-test snapshots

## Bite 2: Common Phoenix 6 Devices
- [Talon FX](./talonfx.md): Integrated brushless motor controller (Kraken X60 / Falcon 500) with onboard PID and Motion Magic
- [CANivore](./canivore.md): USB-to-CAN-FD adapter for high-bandwidth systems like swerve drives
- [CANcoder](../ctre/cancoder.md): Absolute magnetic encoder for mechanisms and swerve steering

## Bite 3: Integration Tips
- Pass a `phoenix6.CANBus` object (such as `CANBus(CANPort.CAN_S0)` or `CANBus("canivore")`) when constructing any Phoenix 6 device
- Prefer onboard closed-loop control (PID / Motion Magic) over software loops in Python
- If CAN bus utilization climbs above ~70%, move high-rate devices onto a [CANivore](./canivore.md)

## Official Documentation
- [CTRE Phoenix 6 Documentation](https://v6.docs.ctr-electronics.com/)

{{#authors lmaxwell24}}
