# NetworkTables (NT4)

## Why Does NetworkTables Exist?

Your robot's computer has no monitor, mouse, or keyboard bolted to it on the competition field. **NetworkTables (NT4)** is WPILib's live shared "bulletin board" over the field network:
- **The robot posts** numbers, poses, and status flags to named topics (like `/Robot/BatteryVoltage`).
- **Dashboards** ([Elastic](./elastic.md), [AdvantageScope](./ascope.md)) display them live on the driver station laptop.
- **Vision cameras** (Limelight, PhotonVision) post detected AprilTag poses for the robot to read.

```mermaid
graph LR
    A[Robot Code] -->|Publish / Subscribe| B[NT4 Bulletin Board]
    B --> C[Elastic Dashboard]
    B --> D[AdvantageScope]
    E[Limelight / Co-Processor] -->|Tag Poses| B
```

> **2027 Note:** Older tutorials sometimes show `from networktables import NetworkTables` or `wpilib.SmartDashboard`. Both are obsolete/removed in 2027—always use **`ntcore` (NT4)** or **PyKit** (`Logger.record_output`).

---

## Bite 1: Publishing and Reading One Value (`ntcore`)

In NT4, you create a **publisher** (to write) or **subscriber** (to read) **once in `__init__`**, and then call `.set(...)` or `.get()` inside `periodic()`:

> **Why create publishers in `__init__`, NOT in `periodic()`?**
> Creating a topic publisher registers a network handle and allocates buffers. Doing that 50 times per second wastes CPU and floods NetworkTables!

```python
from ntcore import NetworkTableInstance


class BatteryMonitor:
    def __init__(self) -> None:
        nt = NetworkTableInstance.get_default()
        self.voltage_pub = nt.get_double_topic("/Robot/BatteryVoltage").publish()
        self.ready_pub = nt.get_boolean_topic("/Robot/Ready").publish()

    def update(self, volts: float, ready: bool) -> None:
        self.voltage_pub.set(volts)
        self.ready_pub.set(ready)
```

To read a value back (always supplying a safe default in case the sender hasn't published yet):

```python
voltage_sub = NetworkTableInstance.get_default().get_double_topic(
    "/Robot/BatteryVoltage"
).subscribe(0.0)

current_volts = voltage_sub.get()  # Returns 0.0 until a value arrives
```

---

## Bite 2: Sending Geometry & Swerve Arrays (`WPIStruct` Topics)

Instead of splitting a `Pose2d` into three separate numbers (`x`, `y`, `deg`), NT4 can send whole WPILib structs directly so AdvantageScope and Elastic draw your robot on the field automatically:

```python
from ntcore import NetworkTableInstance
from wpimath import ChassisVelocities, Pose2d, SwerveModuleVelocity


class DriveTelemetry:
    def __init__(self) -> None:
        nt = NetworkTableInstance.get_default()
        self.pose_pub = nt.get_struct_topic("/Drive/Pose", Pose2d).publish()
        self.swerve_pub = nt.get_struct_array_topic(
            "/Drive/States", SwerveModuleVelocity
        ).publish()
        self.speeds_pub = nt.get_struct_topic(
            "/Drive/Speeds", ChassisVelocities
        ).publish()

    def update(self, pose: Pose2d, states: list[SwerveModuleVelocity], speeds: ChassisVelocities) -> None:
        self.pose_pub.set(pose)
        self.swerve_pub.set(states)
        self.speeds_pub.set(speeds)
```

---

## Bite 3: How PyKit Simplifies Most Telemetry

You do **not** need to hand-write `ntcore` publishers for every debug value! Calling PyKit's `Logger.record_output(...)` automatically writes the value to your `.wpilog` file **and** publishes it over NT4 via `NT4Publisher`:

```python
from pykit.logger import Logger

Logger.record_output("RobotState/EstimatedPose", pose)
Logger.record_output("Intake/HasGamePiece", True)
```

Use `ntcore` directly mainly for:
1. Talking to **Limelight / PhotonVision** tables.
2. Sending **Elastic** dashboard commands (`/Elastic/SelectedTab`).
3. Live tuning numbers (`LoggedTunableNumber` under `/Tuning/<key>`).

---

## Bite 4: Reading Every Update with `read_queue()` (For Vision)

If a camera sends 2 updates between robot loops, `.get()` only gives you the newest one. Calling **`.read_queue()`** returns every buffered sample along with its exact NT4 timestamp (in **nanoseconds** in RobotPy 2027):

```python
botpose_sub = (
    NetworkTableInstance.get_default()
    .get_table("limelight-fl")
    .get_double_array_topic("botpose_orb_wpiblue")
    .subscribe([])
)

for sample in botpose_sub.read_queue():
    timestamp_sec = sample.time * 1e-9  # Nanoseconds -> seconds
    vals = sample.value
```

## Official Documentation

- [WPILib NetworkTables (NT4) Guide](https://docs.wpilib.org/en/stable/docs/software/networktables/index.html)
- [RobotPy `ntcore` API Reference](https://robotpy.readthedocs.io/en/stable/ntcore/index.html)
- [AdvantageScope](./ascope.md)

{{#authors lmaxwell24}}
