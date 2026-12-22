# Higher-Order Controllers

Once you are comfortable with PID, PIDF, and Profiled PID, you may encounter two advanced controller families in FRC:
1. **LQR (Linear-Quadratic Regulator):** Uses a physics model (`wpimath.Models`) to automatically pick optimal feedback gains rather than guessing `kp` and `kd` by hand. *(Requires `numpy`.)*
2. **Holonomic Swerve Controllers:** Combines three PID controllers (`x`, `y`, and heading `theta`) with velocity feedforward so a swerve drive can move and spin to an exact field pose simultaneously.

> **Note:** On Team 1757's competition robot, `PPHolonomicDriveController` (PathPlanner) already implements holonomic swerve tracking for you!

## 1. Computing Optimal Gains with LQR (`LinearQuadraticRegulator_1_1`)

```python
from wpimath import DCMotor, LinearQuadraticRegulator_1_1, Models

# Describe the flywheel physics (Kraken X60, inertia, gearing)
flywheel_plant = Models.flywheel(DCMotor.kraken_x60(), j=0.001, gearing=1.0)

# Tradeoff: tolerates ~10 rad/s error vs. up to 12 V battery effort
lqr = LinearQuadraticRegulator_1_1(
    flywheel_plant,
    qelems=(10.0,),
    relems=(12.0,),
    dt=0.02,
)
optimal_gain_k = lqr.K()
```

## 2. How a Holonomic Swerve Controller Works Under the Hood

```python
import math
from wpimath import (
    ChassisVelocities,
    PIDController,
    Pose2d,
    SwerveDrive4Kinematics,
    SwerveModuleVelocity,
)


class HolonomicSwerveController:
    def __init__(
        self,
        kinematics: SwerveDrive4Kinematics,
        x_pid: PIDController,
        y_pid: PIDController,
        theta_pid: PIDController,
    ) -> None:
        self.kinematics = kinematics
        self.x_pid = x_pid
        self.y_pid = y_pid
        self.theta_pid = theta_pid
        self.theta_pid.enable_continuous_input(-math.pi, math.pi)

    def calculate(
        self,
        current_pose: Pose2d,
        target_pose: Pose2d,
        ff_vx: float = 0.0,
        ff_vy: float = 0.0,
        ff_omega: float = 0.0,
    ) -> tuple[SwerveModuleVelocity, ...]:
        vx = ff_vx + self.x_pid.calculate(current_pose.x, target_pose.x)
        vy = ff_vy + self.y_pid.calculate(current_pose.y, target_pose.y)
        omega = ff_omega + self.theta_pid.calculate(
            current_pose.rotation().radians(),
            target_pose.rotation().radians(),
        )

        field_speeds = ChassisVelocities(vx, vy, omega)
        robot_speeds = field_speeds.to_robot_relative(current_pose.rotation())
        return self.kinematics.to_swerve_module_velocities(robot_speeds)
```

## Official Documentation

- [WPILib State-Space & LQR Introduction](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-intro.html)
- [PathPlanner](../pp.md)

{{#authors lmaxwell24}}
