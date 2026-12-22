# RobotPy

**RobotPy** is the Python version of **WPILib**—the official software library used by FIRST Robotics Competition (FRC) teams to turn Python code into real robot movement. If you have just finished the [Python basics](../python/README.md), this section shows how those building blocks (variables, functions, classes, and modules) control motors, read sensors, and run autonomous routines.

## How a Robot Program Works (Big Picture)

At competition, the robot's computer (**SystemCore** / **roboRIO**) runs your code in a loop **50 times every second** (once every 20 milliseconds):

```mermaid
flowchart LR
    A["Step 1: Read Sensors & Controllers"] --> B["Step 2: Decide What To Do"]
    B --> C["Step 3: Command Motors"]
    C --> D["Step 4: Log Data for Debugging"]
    D -->|Wait until 20 ms| A
```

Instead of putting everything in one giant file, Team 1757 organizes robot code into clean layers:

```mermaid
graph TD
    A[robot.py - Main 50 Hz Loop] --> B[RobotContainer - Wiring Hub]
    B --> C[Subsystems - Hardware Owners]
    B --> D[Commands - Robot Actions]
    B --> E[OperatorInterface - Driver Sticks & Buttons]

    C --> H[Motors & Sensors]
    C --> L[PyKit Logger - .wpilog & NT4]
    L --> AS[AdvantageScope & Elastic]
```

## Recommended Learning Path

You do **not** need to read every page in order before writing code! Follow this path based on your experience:

### 1. Start Here (First-Time Programmers)
1. **[Robot File Structure](./file.md)** — Why robot code is split across `robot.py`, `robotcontainer.py`, `subsystems/`, and `commands/`.
2. **[Constants](./constants.md)** — Why we keep measurements, motor IDs, and tuning numbers in `constants/`.
3. **[Motor Controllers](./motors.md)** — How code tells a motor to spin (and why we set current limits).
4. **[Sensors and Encoders](./sensors.md)** — How the robot measures distance, angle, and game pieces.
5. **[Subsystems](./subsystem.md)** — Wrapping hardware into clean, reusable Python classes.
6. **[PyKit (Logging & Replay)](./pykit.md)** — Recording inputs/outputs and replaying matches offline.
7. **[Commands](./commands.md)** & **[Command Groups](./commandgroups.md)** — Turning subsystems into actions and sequences.
8. **[From Controller to Action](./controls.md)** — Mapping Xbox sticks and buttons to commands.

### 2. Debugging, Tuning & Visualization
9. **[Testing and Simulation](./testing.md)** — Testing code on your laptop before touching the robot.
10. **[NetworkTables (NT4)](./nettables.md)** — Sending live values between the robot and your laptop.
11. **[AdvantageScope](./ascope.md)** & **[Elastic Dashboard](./elastic.md)** — Graphing logs and building the driver cockpit.
12. **[Controllers (Bang-Bang, PID, PIDF)](./controller/README.md)** — Making mechanisms hit targets accurately without overshooting.

### 3. Advanced Competition Systems (Read When Needed)
13. **[Geometry](./geo.md)** — 2D/3D positions, field coordinates, and swerve math.
14. **[PathPlanner](./pp.md)** — Driving smooth autonomous paths.
15. **[Vision Integration](./vision.md)** — Using AprilTag cameras to fix odometry drift.
16. **[Kalman Filter](./kalman.md)** & **[Higher-Order Controllers](./controller/high.md)** — State-space estimation and LQR.

---

## Quick Reference: RobotPy 2027 Conventions

Team 1757 targets **RobotPy `2027.1.0+`** (Python `>= 3.12`) on **SystemCore** hardware. If you look at older online tutorials or 2024–2026 code, watch out for these key differences:

| Topic | Older RobotPy (<= 2026) | RobotPy 2027 (Current) | Why It Changed |
|---|---|---|---|
| **Method naming** | `camelCase` (`isFinished()`) | `snake_case` (`is_finished()`) | Matches standard Python (PEP 8) |
| **`wpimath` imports** | `from wpimath.geometry import Pose2d` | `from wpimath import Pose2d` | Simpler, flattened module layout |
| **Entry point** | `wpilib.run(MyRobot)` | `wpilib.RobotBase.main(MyRobot)` | Unified robot & OpMode launcher |
| **Dashboards** | `SmartDashboard` / `SendableChooser` | `ntcore`, `wpiutil.Alert`, `OpMode`s | Cleaner NT4-native telemetry |
| **Timestamps** | Seconds / microseconds | **Nanoseconds** (`RobotController.get_time()`) | Higher timing precision |
| **Package manager** | `pipenv` | `uv` + `pyproject.toml` | Much faster installs & lockfiles |

## Official Documentation References

Whenever you see a library class and want to check all of its methods, check the official docs:
- [RobotPy Official Documentation](https://robotpy.readthedocs.io/) — Python API docs for WPILib, `wpimath`, `commands2`, and `ntcore`
- [WPILib Documentation](https://docs.wpilib.org/) — Concepts, tutorials, and FRC software architecture
- [PyKit / AdvantageKit Docs](https://docs.advantagekit.org/) — Hardware IO separation, logging, and replay concepts
- [CTRE Phoenix 6 Docs](https://v6.docs.ctr-electronics.com/) & [REVLib Docs](https://docs.revrobotics.com/revlib) — Motor controller & sensor references

{{#authors lmaxwell24}}
