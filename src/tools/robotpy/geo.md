# Geometry & Coordinate Systems

## Why Do We Need Geometry Classes Instead of Plain `(x, y)` Variables?

In robot code, you constantly need to answer questions like:
- *"Where is the robot on the field right now?"*
- *"The driver wants to drive 2 m/s toward the Red wall, but the robot is spun 90° sideways—how fast should each wheel spin?"*
- *"How far is the shooter from the scoring target, and what angle should the robot face?"*

Doing all that trigonometry (`sin`, `cos`, `atan2`, angle wrap-around from `179°` to `-179°`) by hand is error-prone. `wpimath` gives you clean objects that handle units, wrap-around, and coordinate transforms automatically.

---

## Bite 1: The Core Building Blocks (`wpimath`)

In RobotPy 2027, geometry and kinematics classes import directly from `wpimath`:

| Class | What It Represents | Common Example |
|---|---|---|
| `Translation2d(x, y)` | A point or 2D distance vector (meters) | `Translation2d(1.5, 2.0)` |
| `Rotation2d(rad)` | An angle that wraps cleanly across ±180° | `Rotation2d.from_degrees(90)` |
| `Pose2d(x, y, rot)` | Where a robot is **and** which way it faces | `Pose2d(1.5, 2.0, Rotation2d.from_degrees(90))` |
| `Transform2d` | A relative move/shift applied to a `Pose2d` | `next_pose = pose + Transform2d(...)` |
| `ChassisVelocities` | Robot speed (`vx`, `vy` m/s, `omega` rad/s) | `ChassisVelocities(2.0, 0.0, 1.0)` |
| `SwerveModuleVelocity` | One swerve wheel's speed & steering angle | `SwerveModuleVelocity(3.0, Rotation2d())` |

### Field vs. Robot Coordinates (Why "Blue Origin"?)

```mermaid
graph TD
    A["Field Frame (Blue Origin: +X toward Red, +Y left)"] -->|to_robot_relative| B["Robot Frame (+X robot front, +Y robot left)"]
    B -->|SwerveDrive4Kinematics| C[4 Wheel Velocities & Angles]
```

- **Field Coordinate System:** Origin `(0, 0)` is always the Blue alliance right corner (`+X` points downfield toward Red, `+Y` points left from Blue's driver station). Using **one shared field map** lets PathPlanner, AprilTags, and AdvantageScope agree on every coordinate!
- **Robot Coordinate System:** `+X` is forward out the front of the robot, `+Y` is left, `+omega` is counter-clockwise rotation.

---

## Bite 2: Distance, Aiming & Transforms

```python
from math import atan2
from wpimath import Pose2d, Rotation2d, Transform2d, Translation2d

robot_pose = Pose2d(2.0, 3.0, Rotation2d.from_degrees(0))
target = Translation2d(5.0, 4.0)

# Distance in meters
distance_m = robot_pose.translation().distance(target)

# Heading needed to face the target
angle_to_target = Rotation2d(atan2(target.y - robot_pose.y, target.x - robot_pose.x))

# Shift a pose 1.0 meter forward along the robot's current facing direction
new_pose = robot_pose + Transform2d(Translation2d(1.0, 0.0), Rotation2d())
```

> **2027 Tip:** `Pose2d` and `Translation2d` expose `.x` and `.y` directly. Also note that `Translation2d.angle()` returns `None` for `(0, 0)`, so use `atan2(dy, dx)` or check for `None`.

---

## Bite 3: Field-Relative Driving & Swerve Kinematics

**Why convert `ChassisVelocities` from field-relative to robot-relative?**
The driver pushes the thumbstick away from the driver station (`field +X`). Because the robot might be turned sideways at `90°`, `speeds.to_robot_relative(robot_heading)` rotates that velocity vector into the robot's frame, and `SwerveDrive4Kinematics` splits it across the 4 corners:

```python
from wpimath import (
    ChassisVelocities,
    Rotation2d,
    SwerveDrive4Kinematics,
    Translation2d,
)

kinematics = SwerveDrive4Kinematics(
    Translation2d(0.24, 0.26),   # Front Left
    Translation2d(0.24, -0.26),  # Front Right
    Translation2d(-0.24, 0.26),  # Back Left
    Translation2d(-0.24, -0.26), # Back Right
)

field_speeds = ChassisVelocities(vx=2.0, vy=0.0, omega=1.0)
robot_speeds = field_speeds.to_robot_relative(Rotation2d.from_degrees(90))

raw_wheels = kinematics.to_swerve_module_velocities(robot_speeds)
# Scale speeds proportionally if any corner exceeds max physical wheel speed (4.5 m/s)
wheel_targets = SwerveDrive4Kinematics.desaturate_wheel_velocities(raw_wheels, 4.5)
```

---

## Bite 4: Alliance Flipping (Red vs. Blue)

If an autonomous score target is written in Blue-origin coordinates (`x = 2.0 m` from the Blue wall), on the Red alliance that same target sits `FIELD_LENGTH - 2.0` from Blue's wall and rotated `180°`:

```python
from wpilib import Alliance, MatchState
from wpimath import Pose2d, Rotation2d

FIELD_LENGTH = 16.54
FIELD_WIDTH = 8.07


def flip_pose_for_alliance(blue_pose: Pose2d) -> Pose2d:
    if MatchState.get_alliance() == Alliance.RED:
        return Pose2d(
            FIELD_LENGTH - blue_pose.x,
            FIELD_WIDTH - blue_pose.y,
            blue_pose.rotation() + Rotation2d.from_degrees(180),
        )
    return blue_pose
```

## Official Documentation

- [WPILib Geometry Classes](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/geometry/index.html)
- [WPILib Swerve Kinematics](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-kinematics.html)
- [RobotPy `wpimath` API Reference](https://robotpy.readthedocs.io/en/stable/wpimath/index.html)

{{#authors lmaxwell24}}
