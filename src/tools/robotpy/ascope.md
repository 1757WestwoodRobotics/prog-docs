# AdvantageScope

## Why Use AdvantageScope Instead of `print()`?

When a bug happens during a 15-second autonomous routine, `print()` statements scroll off the screen too fast to read and disappear as soon as the robot powers off.

**AdvantageScope** (developed by FRC Team 6328) is an engineering viewer that records and graphs **every single value** your robot produces—at 50 frames per second—so you can rewind a match, inspect swerve wheel angles, tune PID curves, and compare real runs against simulation replay.

```mermaid
graph LR
    A[PyKit Logger] -->|Writes .wpilog to USB| B[AdvantageScope Offline Analysis]
    A -->|Streams live NT4| C[AdvantageScope Live Tuning]
    B --> D[Line Graphs / 2D Field / 3D Robot / Swerve / Console]
```

---

## Bite 1: Installing & Connecting

1. Download AdvantageScope from [GitHub Releases](https://github.com/Mechanical-Advantage/AdvantageScope/releases).
2. **Live mode (in the pit or simulation):** Click `File -> Connect to Simulator` (for `uv run robotpy --main src/robot.py sim`) or `Connect to Robot` (`roborio-1757-frc.local`).
3. **Post-match mode:** Open the `.wpilog` file saved on the robot's USB flash drive (`/U/logs/`) or your laptop's log folder.

---

## Bite 2: Recording Values with PyKit

Team 1757 starts PyKit's `Logger` in `robot.py` so every input, output, console print, and alert is saved to `.wpilog` (with **nanosecond** timestamps) and mirrored over NT4:

```python
from pykit.logger import Logger
from pykit.networktables.nt4publisher import NT4Publisher
from pykit.wpilog.wpilogwriter import WPILOGWriter

# Inside Robot.__init__ (real or simulation):
Logger.add_data_receiver(WPILOGWriter())      # Saves .wpilog on disk / USB
Logger.add_data_receiver(NT4Publisher(True))  # Streams live to AdvantageScope
Logger.start()
```

You can log values in two easy ways:

1. **One line anywhere (`Logger.record_output`):**
   ```python
   from pykit.logger import Logger

   Logger.record_output("RobotState/EstimatedPose", pose)
   Logger.record_output("Shooter/TargetRPS", target_rps)
   ```
2. **Automatic method/property logging (`@autolog_output`):**
   ```python
   from commands2 import Subsystem
   from pykit.autolog import autolog_output, autologgable_output
   from wpimath import SwerveModuleVelocity

   @autologgable_output
   class DriveSubsystem(Subsystem):
       @autolog_output(key="drive/swerve/actual")
       def get_module_states(self) -> tuple[SwerveModuleVelocity, ...]:
           return tuple(m.state for m in self.modules)
   ```

> **Logging `Mechanism2d` in 2027:** Because `SmartDashboard` was removed in WPILib 2027, send `Mechanism2d` widgets via `Logger.record_output("Arm/Mechanism2d", self.mechanism)`.

---

## Bite 3: The 4 AdvantageScope Tabs Beginners Use Most

### 1. Line Graph (PID Tuning & Sensor Debugging)
Drag numeric topics like `Shooter/TargetRPS` and `Shooter/ActualRPS` onto the same axis. You immediately see if your motor is overshooting, oscillating, or lagging behind battery voltage.

### 2. 2D & 3D Field (Odometry, Vision & Auto Paths)
Drag `Pose2d` topics (`RobotState/EstimatedPose`, `Sim/RobotPose`, `PathPlanner/CurrentPath`) onto **Field** or **3D Field**. Drag `Pose3d` arrays (`Vision/Summary/TagPoses`) to confirm which AprilTags the cameras see.

### 3. Swerve Tab
Drag `drive/swerve/actual`, `drive/swerve/expected` (`SwerveModuleVelocity` arrays), and robot rotation onto the **Swerve** tab to verify all four wheels point and spin in the right direction—before putting the robot on the carpet!

### 4. Console & Alerts
PyKit automatically saves `print()` output, Python tracebacks, and `wpiutil.Alert` messages into the `.wpilog` timeline so you can jump straight to the exact second an error happened.

---

## Bite 4: Comparing Real vs. Replay Logs

After running a PyKit log replay (`LOG_PATH=match.wpilog uv run python src/robot.py sim`), open the generated `*_sim.wpilog` in AdvantageScope. You will see both **`RealOutputs/`** (from the real match) and **`ReplayOutputs/`** (from your laptop re-running the code), letting you verify that a bug fix changed behavior exactly as intended.

## Best Practices

1. **Always log both `expected` and `actual`** for any controlled mechanism.
2. **Use hierarchical names** (`Subsystem/Component/Value`) so the AdvantageScope tree stays organized.
3. **Check loop timing** (`Timing/RobotPeriodic/TotalMS`) to verify your code stays well below `20 ms`.

## Official Documentation

- [AdvantageScope Documentation](https://docs.advantagescope.org/)
- [AdvantageScope GitHub](https://github.com/Mechanical-Advantage/AdvantageScope)
- [PyKit / AdvantageKit Logging](https://docs.advantagekit.org/)

{{#authors lmaxwell24}}
