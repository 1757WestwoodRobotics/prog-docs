# Vision Integration

## Why Do We Need Vision If We Already Have Wheel Encoders?

Wheel odometry (encoders + gyro) updates very fast (50 Hz), **but wheels slip** whenever the robot accelerates hard, drives over a bump, or gets pushed by defense. Over a 2.5-minute match, tiny slips add up until your robot thinks it's half a meter away from where it really is!

**AprilTags** act like known GPS beacons bolted around the field walls. When a camera (like a Limelight or PhotonVision camera) spots an AprilTag, it computes the robot's true field `Pose2d` and gently corrects the drifted odometry inside `RobotState`'s pose estimator.

```mermaid
graph LR
    A[Limelight Camera] -->|NT4 botpose + latency| B[VisionSubsystemIO]
    B -->|"@autolog inputs"| C[VisionSubsystem Filtering]
    C -->|Reject blurry / impossible poses| D[Scale Trust by Distance]
    D -->|add_vision_measurement| E[RobotState Pose Estimator]
```

---

## Bite 1: Why We Filter Camera Poses (Never Blindly Trust Vision!)

A camera frame can occasionally misread a distant blurry AprilTag and claim the robot jumped 10 meters into a wall or 2 meters in the air. Before fusing any vision pose into `RobotState`, Team 1757 checks **four sanity rules**:
1. **Did it see at least 1 tag?** (`tag_count > 0`)
2. **If only 1 tag is visible, is the pose ambiguous?** (A single tag seen straight-on can flip front-to-back; reject if `ambiguity > MAX_VISION_AMBIGUITY`.)
3. **Is the robot on the floor?** (Reject if `abs(pose.z) > MAX_VISION_Z_ERROR`, e.g., claiming the robot is floating 1 meter high.)
4. **Is the pose inside the field walls?** (`0 <= x <= field_length` and `0 <= y <= field_width`.)

### Dynamic Trust (Standard Deviations)
Even valid vision frames aren't all equally accurate:
- **Close + 2+ tags:** Very accurate -> small standard deviation (high trust).
- **Far + 1 tag:** Noisy -> larger standard deviation (`average_tag_distance**2 / tag_count`, low trust).
- **MegaTag2 heading:** Because MegaTag2 *uses* our Pigeon2 gyro heading to solve position, we set `angular_std_dev = float("inf")` so vision never fights the gyro!

---

## Bite 2: Vision IO Interface (`visionio.py`)

Just like the drivetrain, vision keeps hardware/NT4 reading inside `VisionSubsystemIO` so PyKit can replay camera observations offline:

```python
from dataclasses import dataclass, field
from enum import Enum

from pykit.autolog import autolog
from wpimath import Pose3d, Transform3d
from wpiutil.wpistruct import make_wpistruct, uint32


class ObservationType(Enum):
    MEGATAG_1 = 0
    MEGATAG_2 = 1
    PHOTONVISION = 2


@make_wpistruct(name="visionobservation")
@dataclass
class VisionSubsystemPoseObservation:
    timestamp: float = 0.0
    pose: Pose3d = field(default_factory=Pose3d)
    ambiguity: float = 0.0
    tag_count: int = 0
    tags_list: uint32 = uint32(0)
    average_tag_distance: float = 0.0
    observation_type: int = ObservationType.PHOTONVISION.value


class VisionSubsystemIO:
    @autolog
    @dataclass
    class VisionSubsystemIOInputs:
        connected: bool = False
        pose_observations: list[VisionSubsystemPoseObservation] = field(
            default_factory=list
        )
        tag_ids: list[int] = field(default_factory=list)

    def update_inputs(self, inputs: VisionSubsystemIOInputs) -> None:
        """Populate `inputs` from camera NetworkTables or simulation."""

    def update_camera_position(self, transform: Transform3d) -> None:
        """Tell the camera where it is mounted relative to the robot center."""
```

---

## Bite 3: Reading Limelight Over NT4 (`visioniolimelight.py`)

Two subtle details make Limelight integration accurate:
1. **Timestamp Latency Compensation:** A camera image takes ~20–50 ms to capture and process. Subtracting that latency (`sample.time * 1e-9 - latency_ms * 1e-3`) tells `SwerveDrive4PoseEstimator` *when* the photo was taken—not when it arrived—so moving robots don't lag behind!
2. **Coordinate Axes:** WPILib uses `+Y` = left, while Limelight's `camerapose_robotspace_set` uses `+Y` = right, so we negate `transform.y` when sending the camera mount position.

```python
from collections.abc import Callable
from math import degrees, radians

from ntcore import DoubleArraySubscriber, NetworkTableInstance
from wpilib import RobotController
from wpimath import Pose3d, Rotation2d, Rotation3d, Transform3d
from wpiutil.wpistruct import uint32

from subsystems.vision.visionio import (
    ObservationType,
    VisionSubsystemIO,
    VisionSubsystemPoseObservation,
)


class VisionSubsystemIOLimelight(VisionSubsystemIO):
    def __init__(
        self,
        name: str,
        transform: Transform3d,
        rotation_supplier: Callable[[], Rotation2d],
    ) -> None:
        super().__init__()
        self.camera_table = NetworkTableInstance.get_default().get_table(name)
        self.rotation_supplier = rotation_supplier

        self.latency_sub = self.camera_table.get_integer_topic("tl").subscribe(0)
        self.megatag1 = self.camera_table.get_double_array_topic("botpose_wpiblue").subscribe([])
        self.megatag2 = self.camera_table.get_double_array_topic("botpose_orb_wpiblue").subscribe([])

        self.cam_pose_pub = self.camera_table.get_double_array_topic("camerapose_robotspace_set").publish()
        self.orientation_pub = self.camera_table.get_double_array_topic("robot_orientation_set").publish()
        self.update_camera_position(transform)

    def _read_observations(
        self,
        subscriber: DoubleArraySubscriber,
        obs_type: ObservationType,
        tag_ids: list[int],
        *,
        use_ambiguity: bool,
    ) -> list[VisionSubsystemPoseObservation]:
        observations: list[VisionSubsystemPoseObservation] = []
        for sample in subscriber.read_queue():
            vals = sample.value
            if not vals:
                continue
            tags_bitmask = 0
            for i in range(11, len(vals), 7):
                tag_id = int(vals[i])
                tag_ids.append(tag_id)
                if 1 <= tag_id <= 32:
                    tags_bitmask |= 1 << (tag_id - 1)
            ambiguity = vals[17] if use_ambiguity and len(vals) >= 18 else 0.0
            observations.append(
                VisionSubsystemPoseObservation(
                    sample.time * 1e-9 - vals[6] * 1e-3,
                    Pose3d(
                        vals[0], vals[1], vals[2],
                        Rotation3d(radians(vals[3]), radians(vals[4]), radians(vals[5])),
                    ),
                    ambiguity,
                    int(vals[7]),
                    uint32(tags_bitmask),
                    vals[9],
                    obs_type.value,
                )
            )
        return observations

    def update_inputs(self, inputs: VisionSubsystemIO.VisionSubsystemIOInputs) -> None:
        # Check if camera updated within the last 250 ms
        inputs.connected = (
            (RobotController.get_time() - self.latency_sub.get_last_change()) / 1_000_000
        ) < 250
        self.orientation_pub.set([self.rotation_supplier().degrees(), 0, 0, 0, 0, 0])
        NetworkTableInstance.get_default().flush()

        tag_ids: list[int] = []
        obs = self._read_observations(
            self.megatag1, ObservationType.MEGATAG_1, tag_ids, use_ambiguity=True
        )
        obs.extend(
            self._read_observations(
                self.megatag2, ObservationType.MEGATAG_2, tag_ids, use_ambiguity=False
            )
        )
        inputs.pose_observations = obs
        inputs.tag_ids = tag_ids

    def update_camera_position(self, transform: Transform3d) -> None:
        self.cam_pose_pub.set([
            transform.x,
            -transform.y,
            transform.z,
            degrees(transform.rotation().x),
            degrees(transform.rotation().y),
            degrees(transform.rotation().z),
        ])
```

## Official Documentation

- [Limelight AprilTag & MegaTag Docs](https://docs.limelightvision.io/docs/docs-limelight/pipeline-apriltag/apriltags)
- [WPILib AprilTags & Pose Estimation](https://docs.wpilib.org/en/stable/docs/software/vision-processing/apriltag/apriltag-intro.html)
- [PhotonVision Docs](https://docs.photonvision.org/)
- [Team 1757 Vision Tools](../vision/README.md)

{{#authors lmaxwell24}}
