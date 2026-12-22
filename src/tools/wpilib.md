# WPILib

If you tried to program an FRC robot from scratch, you would have to write low-level Linux hardware drivers, CAN bus packet decoders, and field-networking code before a single wheel could spin. **WPILib** (the *Worcester Polytechnic Institute Library*) solves that problem for every FRC team—it is the official software library that handles the low-level robot infrastructure so you can focus on driving, mechanisms, and autonomous strategy.

---

## Bite 1: What WPILib Actually Does

At its core, WPILib connects three things together: your **Driver Station laptop**, your **Python robot code**, and the **physical hardware** on the robot.

```mermaid
flowchart LR
    DS["Driver Station (Laptop)"] <-->|"NT4 & Control Packets"| LOOP["Your Code (50 Hz Loop)"]
    LOOP <-->|"HAL (Hardware Abstraction Layer)"| HW["Motors, Sensors & Pneumatics"]
```

1. **The HAL (Hardware Abstraction Layer):**
   Your code should not have to care whether a motor signal is going to a real motor controller on the robot or a physics simulator on your laptop. The **HAL** sits between your code and the hardware, translating standard WPILib calls into real electrical/CAN signals—or into simulated values when you test on your laptop.
2. **The Driver Station:**
   During a match, the FRC Driver Station software on the driver laptop sends enable/disable states, the current match mode (**Autonomous**, **Teleop**, or **Test**), and live joystick/Xbox controller inputs to the robot over the field network.
3. **The 50 Hz Loop (20 ms Cycle):**
   Once your robot program starts, WPILib runs your main periodic loop **50 times every second** (once every **20 milliseconds**). Every tick, it reads fresh controller and sensor data, runs your code to decide what to do, and sends updated commands to motors.

---

## Bite 2: WPILib Ecosystem Tools

WPILib is more than a code library—it also includes companion tools that help teams tune mechanisms, plan autonomous paths, and debug matches:

- **SysId (System Identification):**
  Guessing PID and feedforward numbers by trial and error takes hours. SysId runs automated voltage tests on a real mechanism (like a flywheel, elevator, or drivetrain), logs how fast it moves, and calculates accurate physics constants (`kS`, `kV`, `kA`, `kP`) for you.
- **WPILib Simulation & AdvantageScope:**
  Because of the HAL, you can run your robot code on your laptop to catch crashes before touching hardware, and inspect recorded `.wpilog` files or live NetworkTables (`ntcore` NT4) data in AdvantageScope.
- **Third-Party Community Tools (like PathPlanner):**
  Alongside WPILib's built-in tools, teams use community tools such as **PathPlanner** (a third-party visual path-drawing app that integrates with WPILib's trajectory math) to plan smooth autonomous routines.

---

## Bite 3: How RobotPy and `commands2` Wrap WPILib in Python

WPILib's core is written in **C++** so it runs fast and deterministically on robot hardware. **RobotPy** wraps those C++ libraries into Python packages (`wpilib`, `wpimath`, `ntcore`, `wpiutil`), giving you C++ speed with clean, readable Python syntax.

On top of RobotPy, **`commands2`** provides WPILib's **command-based** framework:

- **`Subsystem`:** Owns a physical mechanism (like an intake or elevator) and its motors/sensors.
- **`Command`:** Represents an action (like "spin intake until a game piece is detected") that uses one or more subsystems.
- **`CommandScheduler`:** Runs inside the 50 Hz loop to execute active commands, check button triggers, and prevent two commands from fighting over the same subsystem.

Here is a minimal, valid RobotPy 2027 robot using `wpilib`, `wpimath`, `wpiutil`, and `commands2`:

```python
from commands2.commandscheduler import CommandScheduler
import wpilib
from wpimath import Pose2d
from wpiutil import Alert


class MyRobot(wpilib.TimedRobot):
    def __init__(self) -> None:
        super().__init__()
        self.start_pose = Pose2d()
        self.startup_alert = Alert("system", "Robot initialized!", Alert.Level.LOW)
        self.startup_alert.set(True)

    def robot_periodic(self) -> None:
        # Runs every 20 ms (50 Hz) to update active commands and subsystems
        CommandScheduler.get_instance().run()


if __name__ == "__main__":
    wpilib.RobotBase.main(MyRobot)
```

---

## Bite 4: RobotPy 2027 Highlights

Team 1757 targets **RobotPy `2027.1.0+`** (Python `>= 3.12`) with `uv` and `pyproject.toml`. If you read older FRC tutorials from 2024–2026, watch for these key 2027 changes:

| Feature | What Changed in 2027 | Why It Matters |
|---|---|---|
| **SystemCore** | New FRC robot controller hardware succeeding the roboRIO | Faster CPU, modern CAN buses, and **nanosecond** timestamps (`RobotController.get_time()`) |
| **Flattened `wpimath`** | Import directly from `wpimath` (e.g., `from wpimath import Pose2d`) | Shorter, cleaner imports (only `wpimath.units` remains a submodule) |
| **`wpilib.RobotBase.main`** | Replaces the removed `wpilib.run()` launcher | Unified entry point for both classic `TimedRobot` and `OpMode` robots |
| **`OpMode`s** | First-class mode classes (`OpModeRobot` / PyKit `LoggedOpModeRobot`) | Cleanly separates autonomous and teleop routines into modular modes |
| **`wpiutil.Alert` & NT4** | `SmartDashboard`, `SendableChooser`, and `LiveWindow` are removed | Use `wpiutil.Alert` for driver warnings and `ntcore` (or PyKit) for live telemetry |
| **`snake_case` APIs** | Methods use Pythonic `snake_case` (e.g., `robot_periodic()`, `is_finished()`) | Consistent with standard Python (PEP 8) |

---

## Next Steps & Official Documentation

- **Ready to write Team 1757 robot code?** Continue to the **[RobotPy Guide](./robotpy/README.md)** to learn our project layout, subsystems, commands, and PyKit logging.
- **Want the official reference?** Check out the **[WPILib Documentation](https://docs.wpilib.org/)** for deep dives on HAL, control theory, SysId, and FRC architecture.

{{#authors lmaxwell24}}
