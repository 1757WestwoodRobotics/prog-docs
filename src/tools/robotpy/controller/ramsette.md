# Trajectory Tracking (LTV Unicycle / Legacy Ramsete)

## What Is This For?

If you build a **differential (tank) drivetrain** (left wheels + right wheels, like a KitBot), driving along a curved autonomous path requires adjusting forward speed and turning rate together so the robot stays on the curve.

In older WPILib versions, teams used `RamseteController` and `commands2.RamseteCommand`. In RobotPy 2027, those were replaced by **`wpimath.LTVUnicycleController`**, which tracks curved trajectories more cleanly across slow and fast speeds.

> **Do I need this on Team 1757's competition robot?**
> No—our competition robot uses a **4-corner swerve drive** controlled by [PathPlanner](../pp.md). Read this page only if you are programming a tank/differential drivetrain.

## RobotPy 2027 Example (`LTVUnicycleController`)

```python
from wpimath import DifferentialDriveKinematics, LTVUnicycleController, Pose2d

kinematics = DifferentialDriveKinematics(track_width=0.60)
controller = LTVUnicycleController(dt=0.02)
controller.set_tolerance(Pose2d(0.05, 0.05, 0.05))


def follow_step(current_pose: Pose2d, desired_pose: Pose2d, desired_vx: float, desired_omega: float):
    chassis_vel = controller.calculate(
        current_pose, desired_pose, desired_vx, desired_omega
    )
    wheel_vels = kinematics.to_wheel_velocities(chassis_vel)
    return wheel_vels.left, wheel_vels.right
```

## Official Documentation

- [WPILib LTV Unicycle Controller](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/trajectories/ltv.html)
- [PathPlanner](../pp.md)

{{#authors lmaxwell24}}
