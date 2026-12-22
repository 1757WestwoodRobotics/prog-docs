# Vision Systems

Vision processing is a critical component in modern FRC robots, enabling autonomous targeting, field localization, and game piece detection. Instead of running heavy image processing on the main robot controller, we offload camera math to dedicated coprocessors (like Limelight or a Raspberry Pi running PhotonVision) and send lightweight target data over NetworkTables 4 (`ntcore`). Team 1757 uses multiple vision solutions depending on competition requirements and available hardware.

## Vision System Architecture

```mermaid
graph TD
    A[Field Vision] --> B[Target Detection]
    A --> C[Robot Localization]
    A --> D[Game Piece Recognition]
    
    B --> E[Limelight]
    B --> F[PhotonVision]
    C --> G[AprilTags]
    C --> H[Odometry Fusion]
    D --> I[Color Detection]
    D --> J[Shape Recognition]
    
    E --> K[NetworkTables]
    F --> K
    G --> K
    
    K --> L[Robot Code]
    L --> M[Auto Alignment]
    L --> N[Pose Estimation]
    L --> O[Autonomous Navigation]
    
    style E fill:#ff9800
    style F fill:#4caf50
    style G fill:#2196f3
    style L fill:#9c27b0
```

## Vision Solutions Overview

### Hardware Platforms

| Solution | Hardware | Pros | Cons | Best Use Case |
|----------|----------|------|------|---------------|
| **Limelight** | Dedicated vision computer | Plug-and-play, optimized | Expensive, less flexible | Targeting, simple detection |
| **PhotonVision** | Raspberry Pi, Orange Pi | Cost-effective, flexible | Requires setup | Multi-camera, complex processing |
| **Custom OpenCV** | Any coprocessor | Maximum control | Development intensive | Specialized applications |

### Communication Architecture

```mermaid
sequenceDiagram
    participant R as Robot Code
    participant N as NetworkTables
    participant V as Vision System
    participant C as Camera
    
    C->>V: Raw Image Data
    V->>V: Image Processing
    V->>N: Vision Data (pose, targets)
    N->>R: Subscribe to Vision Data
    R->>R: Control Logic
    R->>N: Command Data
    N->>V: Robot State Info
```

## Key Concepts

### Target Detection
- **Retroreflective tape**: High-contrast targeting for game elements
- **Color filtering**: HSV color space filtering for game pieces
- **Contour analysis**: Shape and area filtering for target validation
- **Multi-target tracking**: Tracking multiple targets simultaneously

### Robot Localization
- **AprilTags**: Fiducial markers providing precise 6DOF pose estimation
- **Pose estimation**: 3D position and orientation calculation
- **Sensor fusion**: Combining vision with odometry for robust localization
- **Field mapping**: Using known target positions for global positioning

## Integration with Robot Code

### NetworkTables 4 (`ntcore`) Communication

In RobotPy 2027, the legacy `networktables` (`pynetworktables`) package is removed. Use `ntcore` (`NetworkTableInstance`) with typed topic subscribers and `commands2.Subsystem`. Notice that NT4 sample timestamps (`sample.time` and `get_last_change()`) and `RobotController.get_time()` are in **nanoseconds** (multiply by `1e-9` to convert to seconds).

```python
import commands2
from ntcore import NetworkTableInstance
from wpilib import RobotController


class VisionSubsystem(commands2.Subsystem):
    def __init__(self) -> None:
        super().__init__()
        inst = NetworkTableInstance.get_default()
        self.limelight = inst.get_table("limelight")
        self.photonvision = inst.get_table("photonvision")

        # Subscribe to NT4 topics once during initialization
        self.tv_sub = self.limelight.get_integer_topic("tv").subscribe(0)
        self.tx_sub = self.limelight.get_double_topic("tx").subscribe(0.0)
        self.ty_sub = self.limelight.get_double_topic("ty").subscribe(0.0)
        self.ta_sub = self.limelight.get_double_topic("ta").subscribe(0.0)
        self.pose_sub = self.photonvision.get_double_array_topic("robotPose").subscribe(
            [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
        )

    def get_target_data(self) -> dict:
        # Bite 1: Read latest values from NT4 subscribers
        return {
            "valid": self.tv_sub.get() == 1,
            "x_offset": self.tx_sub.get(),
            "y_offset": self.ty_sub.get(),
            "area": self.ta_sub.get(),
            "timestamp_s": self.tx_sub.get_last_change() * 1e-9,
        }

    def get_pose_estimate(self) -> list[float]:
        # Bite 2: Read robot pose from AprilTag detection
        return self.pose_sub.get()

    def is_connected(self) -> bool:
        age_ms = (RobotController.get_time() - self.tv_sub.get_last_change()) / 1_000_000.0
        return age_ms < 250.0
```

### Auto-Alignment Commands

In RobotPy 2027, commands subclass `commands2.Command` (not `CommandBase`), override `is_finished()` in `snake_case`, and import `PIDController` directly from the flattened `wpimath` module.

```python
from wpimath import PIDController


class AlignToTarget(commands2.Command):
    def __init__(self, drivetrain, vision: VisionSubsystem) -> None:
        super().__init__()
        self.drivetrain = drivetrain
        self.vision = vision
        self.rotation_controller = PIDController(0.05, 0.0, 0.003)
        self.add_requirements(drivetrain)

    def execute(self) -> None:
        target_data = self.vision.get_target_data()
        if target_data["valid"]:
            rotation_speed = self.rotation_controller.calculate(
                target_data["x_offset"], 0.0
            )
            self.drivetrain.arcade_drive(0.0, rotation_speed)

    def is_finished(self) -> bool:
        target_data = self.vision.get_target_data()
        return target_data["valid"] and abs(target_data["x_offset"]) < 2.0  # Within 2 degrees
```

## Performance Considerations

### Latency Optimization
- **Camera settings**: Reduce exposure time, adjust resolution
- **Processing pipeline**: Optimize algorithms, reduce unnecessary calculations
- **Network communication**: Minimize data transmission, use efficient protocols
- **Multi-threading**: Parallel processing for image acquisition and analysis

### Reliability Factors
- **Lighting conditions**: Account for varying field lighting
- **Motion blur**: Handle robot movement during image capture
- **Occlusion handling**: Multiple camera angles, redundant detection
- **Fallback systems**: Graceful degradation when vision is unavailable

## Competition Strategy

### Vision System Selection
- **Game analysis**: Determine vision requirements from game manual
- **Field layout**: Map AprilTag positions and target locations
- **Alliance strategy**: Coordinate with alliance partners on shared targets
- **Backup plans**: Implement vision-independent autonomous modes

## Troubleshooting Guide

### Common Issues
1. **No target detection**: Check lighting, camera focus, thresholds
2. **Jittery targeting**: Tune PID controllers, add filtering
3. **Network latency**: Check NetworkTables connection, reduce data rate
4. **Inconsistent pose**: Verify AprilTag positions, check camera calibration

### Diagnostic Tools
- **Camera stream**: Monitor raw camera feed
- **Processed overlay**: Visualize detection results
- **NetworkTables viewer**: Monitor data transmission
- **Field visualization**: Plot robot pose and targets in AdvantageScope

For official references, see the [WPILib Vision Processing docs](https://docs.wpilib.org/en/stable/docs/software/vision-processing/index.html) and [RobotPy ntcore API](https://robotpy.readthedocs.io/).

{{#authors lmaxwell24}}
