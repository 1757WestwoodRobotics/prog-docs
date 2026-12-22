# From Controller to Action

How does pushing an Xbox thumbstick or pressing the `A` button turn into robot motion? Team 1757 splits this into two clean steps:
1. **`operatorinterface.py`**: Reads the controllers and cleans up raw thumbstick numbers.
2. **`robotcontainer.py`**: Connects buttons (`Trigger`s) and axis callables to `Command`s.

```mermaid
flowchart LR
    A[Raw Thumbstick] --> B["deadband (ignore drift)"]
    B --> C["invert (match +X/+Y)"]
    C --> D["sign_square (smooth slow control)"]
    D --> E["Callable () -> float"]
    E --> F[Drive Command]
```

---

## Bite 1: Simple Button Bindings

In RobotPy 2027, `CommandXboxController` gives you `Trigger` objects for every button (`.a()`, `.right_bumper()`, `.dpad_down()`) using `snake_case` methods:

```python
from commands2.button import CommandXboxController

driver = CommandXboxController(0)  # Port 0 in Driver Station

# Run while held; automatically cancels & stops when released:
driver.x().while_true(DefenseState(self.drive))

# Run once when pressed:
driver.dpad_down().on_true(ResetGyro(self.drive))
```

| Binding Method | When Does the Command Start / Stop? |
|---|---|
| `.while_true(cmd)` | Starts on press, cancels on release (best for holding intake/defense) |
| `.on_true(cmd)` | Starts once when pressed, runs until `is_finished()` (best for gyro reset / presets) |
| `.on_false(cmd)` | Starts once when released |
| `.toggle_on_true(cmd)` | First press starts it, second press cancels it |
| `trig_a.and_(trig_b)` | Only triggers when *both* buttons are held |

---

## Bite 2: Why Do We Shape Thumbstick Axes? (`deadband`, `invert`, `sign_square`)

Raw joystick values go from `-1.0` to `+1.0`, **but raw sticks are hard to drive directly** for three reasons:

1. **Stick Drift (`deadband`):** Worn-out thumbsticks rarely rest at an exact `0.00`—they often read `0.02` or `-0.03` when untouched, making the robot creep slowly when idle. A deadband (`0.05`) forces tiny values near center to `0.0`.
2. **Upside-Down Axes (`invert`):** On an Xbox controller, pushing the stick **up** returns **`-1.0`**, whereas WPILib defines **forward (`+X`)** and **left (`+Y`)** as **positive**. Inverting flips `-1.0` into `+1.0`.
3. **Too Twitchy at Low Speed (`sign_square`):** If you want to line up delicately against a scoring target, tiny stick nudges shouldn't jump the robot to 30% speed. Squaring the input (`0.5 * 0.5 = 0.25`) gives ultra-fine slow control near center while keeping `1.0 * 1.0 = 1.0` at full stick! (`copysign` keeps negative values negative.)

```python
from collections.abc import Callable
from math import copysign

AnalogInput = Callable[[], float]


def deadband(input_fn: AnalogInput, band: float) -> AnalogInput:
    return lambda: 0.0 if abs(val := input_fn()) <= band else val


def invert(input_fn: AnalogInput) -> AnalogInput:
    return lambda: -input_fn()


def sign_square(input_fn: AnalogInput) -> AnalogInput:
    return lambda: copysign((val := input_fn()) * val, val)
```

---

## Bite 3: Why Pass Functions (`self.oi.driver_y`), NOT Numbers (`self.oi.driver_y()`)?

This is one of the most common beginner mistakes in RobotPy:

```python
# BAD: self.oi.driver_y() runs ONCE at boot and freezes 0.0 forever!
AbsoluteRelativeDrive(self.drive, self.oi.driver_y(), ...)

# GOOD: self.oi.driver_y passes the FUNCTION so the command reads live stick input every 20 ms!
AbsoluteRelativeDrive(self.drive, self.oi.driver_y, ...)
```

---

## Bite 4: Team 1757 `OperatorInterface` & Rumble

```python
from commands2 import Command, cmd
from commands2.button import CommandXboxController
from wpilib import GenericHID

from constants.oi import XBOX_JOYSTICK_DEADBAND
from util.helpfultriggerwrappers import deadband, invert, sign_square


class OperatorInterface:
    def __init__(self) -> None:
        self.driver_controller = CommandXboxController(0)

        self.driver_x = sign_square(
            invert(deadband(self.driver_controller.get_left_x, XBOX_JOYSTICK_DEADBAND))
        )
        self.driver_y = sign_square(
            invert(deadband(self.driver_controller.get_left_y, XBOX_JOYSTICK_DEADBAND))
        )
        self.driver_rotation_x = invert(
            deadband(self.driver_controller.get_right_x, XBOX_JOYSTICK_DEADBAND)
        )
        self.driver_rotation_y = invert(
            deadband(self.driver_controller.get_right_y, XBOX_JOYSTICK_DEADBAND)
        )

    def rumble_controllers(self, amount: float = 1.0) -> None:
        hid = self.driver_controller.get_hid()
        hid.set_rumble(GenericHID.RumbleType.LEFT_RUMBLE, amount)
        hid.set_rumble(GenericHID.RumbleType.RIGHT_RUMBLE, amount)

    def rumble_controllers_command(self, amount: float = 1.0) -> Command:
        return cmd.start_end(
            lambda: self.rumble_controllers(amount),
            lambda: self.rumble_controllers(0.0),
        )
```

### Binding Everything in `RobotContainer`

```python
from wpimath import Pose2d

class RobotContainer:
    def configure_button_bindings(self) -> None:
        # Default command runs whenever nothing else is using `self.drive`
        self.drive.set_default_command(
            AbsoluteRelativeDrive(
                self.drive,
                self.oi.driver_y,
                self.oi.driver_x,
                self.oi.driver_rotation_x,
                self.oi.driver_rotation_y,
            )
        )

        driver = self.oi.driver_controller
        # Reset gyro AND vibrate controller for 0.5s so the driver feels confirmation!
        driver.dpad_down().on_true(
            ResetGyro(self.drive).and_then(
                self.oi.rumble_controllers_command().with_timeout(0.5)
            )
        )
        driver.dpad_up().on_true(
            ResetDrive(self.drive, Pose2d(0, 0, 0)).and_then(
                self.oi.rumble_controllers_command().with_timeout(0.5)
            )
        )
        driver.x().while_true(DefenseState(self.drive))
```

## Official Documentation

- [WPILib Binding Commands to Triggers](https://docs.wpilib.org/en/stable/docs/software/commandbased/binding-commands-to-triggers.html)
- [RobotPy `commands2.button` Reference](https://robotpy.readthedocs.io/en/stable/commands2/button.html)

{{#authors lmaxwell24}}
