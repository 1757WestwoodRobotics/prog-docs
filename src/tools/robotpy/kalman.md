# Kalman Filter (State Estimation)

## What Is a Kalman Filter in Plain English?

Suppose you want to know an elevator's height *and* speed, or your robot's position on the field, **but no single source is perfect**:
- A **physics prediction** (*"I applied 6 V for 0.02 s, so it probably moved 3 cm"*) is smooth, **but** drifts over time if friction or weight changes.
- A **sensor measurement** (*encoder or camera*) doesn't drift, **but** has jittery noise or slow updates.

A **Kalman filter** blends both together automatically: it **predicts** where the mechanism should be, then **corrects** that guess using the sensor—giving more weight to whichever source you say is more trustworthy (`state_std_devs` vs. `measurement_std_devs`).

```mermaid
flowchart LR
    U[Applied Voltage u] --> P["Step 1: Predict using Physics Model"]
    P --> C["Step 2: Blend & Correct with Sensor"]
    Y[Sensor Measurement y] --> C
    C --> Out[Smooth Estimate xhat]
```

> **Do beginners need to write `KalmanFilter_*` by hand?**
> Almost never! For drivetrain position, WPILib's `SwerveDrive4PoseEstimator` (covered in [Geometry](./geo.md) and [Sensors](./sensors.md)) already wraps Kalman filtering for you. Reach for `KalmanFilter_*` when doing advanced custom state estimation—and note that WPILib's state-space classes require `numpy` (`uv add numpy`).

## RobotPy 2027 Example (`KalmanFilter_2_1_1`)

In RobotPy 2027, `LinearSystem_2_1_1` and `KalmanFilter_2_1_1` import directly from `wpimath`:

```python
import numpy as np
from wpimath import KalmanFilter_2_1_1, LinearSystem_2_1_1

dt = 0.02  # 50 Hz loop

# 2 states [position, velocity], 1 input [voltage], 1 measurement [position]
A = np.array([[0.0, 1.0], [0.0, -2.0]])
B = np.array([[0.0], [10.0]])
C = np.array([[1.0, 0.0]])
D = np.array([[0.0]])

plant = LinearSystem_2_1_1(A, B, C, D)

# Smaller std dev = higher trust
kalman_filter = KalmanFilter_2_1_1(
    plant,
    state_std_devs=(0.1, 0.5),   # Trust in [position, velocity] model
    measurement_std_devs=(0.01,), # Trust in position sensor
    dt=dt,
)

# Each 20 ms loop:
u = np.array([5.0])  # Applied voltage
y = np.array([1.2])  # Measured encoder position

kalman_filter.predict(u, dt)
kalman_filter.correct(u, y)

estimated_position = kalman_filter.xhat(0)
estimated_velocity = kalman_filter.xhat(1)
```

## Official Documentation

- [WPILib State-Space Observers & Kalman Filters](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/state-space/state-space-observers.html)
- [WPILib Pose Estimators](https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-odometry.html)

{{#authors lmaxwell24}}
