# Debugging & Reading Tracebacks

When your code crashes, Python prints a **traceback**. To a beginner, a wall of red text looks intimidating—like something went horribly wrong. In reality, a traceback is a **treasure map**: it tells you *exactly* what broke, *which line* it broke on, and *how* your program got there.

Learning to read tracebacks calmly and methodically is one of the highest-leverage skills in FRC programming. During build season, you will spend far more time finding and fixing bugs than typing new code.

---

## Bite 1: Read Tracebacks Bottom-to-Top

A Python traceback lists the chain of function calls that led to a crash, in chronological order from top to bottom. **Always start at the bottom and work your way up.**

Suppose you run this code:

```py
def calculate_speed(distance, time):
    return distance / time

def log_speed():
    speed = calculate_speed(10, 0)
    print(f"Speed: {speed}")

log_speed()
```

Python prints this traceback:

```text
Traceback (most recent call last):
  File "robot_math.py", line 8, in <module>
    log_speed()
  File "robot_math.py", line 5, in log_speed
    speed = calculate_speed(10, 0)
  File "robot_math.py", line 2, in calculate_speed
    return distance / time
ZeroDivisionError: division by zero
```

Read it in three steps, starting from the bottom:

1. **The bottom line (`ZeroDivisionError: division by zero`)** tells you **what** went wrong: the exception type and a plain-English message.
2. **The frame right above it (`File "robot_math.py", line 2, in calculate_speed`)** tells you **where** it crashed: file name, line number, function name, and the exact line of code.
3. **The frames above that (`line 5`, `line 8`)** tell you **how** Python got there. If the bottom frame is inside a library (like `wpilib` or `commands2`), keep walking upward until you hit a file *you* wrote—that is usually where the bad input came from.

> **Tip:** In a long RobotPy traceback, 10+ lines at the top or bottom might be inside `wpilib` or `commands2`. Scan upward from the bottom for your own project's file names (`robotcontainer.py`, `drivesubsystem.py`, etc.).

---

## Bite 2: The 5 Most Common Python Errors

### 1. `AttributeError`

**What it means:** You tried to access a method or variable (an *attribute*) that does not exist on that object.

```text
Traceback (most recent call last):
  File "example.py", line 2, in <module>
    print(motor_name.uppercase())
AttributeError: 'str' object has no attribute 'uppercase'
```

**Common causes:**
- A typo in the method or attribute name (e.g., `uppercase()` instead of `upper()`).
- Using an old camelCase name in RobotPy 2027 instead of `snake_case` (e.g., `isFinished()` instead of `is_finished()`).
- A variable is `None` when you expected an object (`AttributeError: 'NoneType' object has no attribute ...`), often because a function had no `return` statement.

```py
motor_name = "kraken_x60"
# Strings use .upper(), not .uppercase()
print(motor_name.upper())
```

---

### 2. `TypeError`

**What it means:** You used a value of the wrong type for an operation or function—or tried to call something like a function when it isn't one.

```text
Traceback (most recent call last):
  File "example.py", line 2, in <module>
    print("RPM: " + 5000)
TypeError: can only concatenate str (not "int") to str
```

**Common causes:**
- Joining a string and a number with `+` instead of an f-string.
- Passing too many or too few arguments to a function.
- Putting `()` after something that is already a number or string (`TypeError: 'float' object is not callable`).

```py
rpm = 5000
# Use an f-string instead of adding a str and an int
print(f"RPM: {rpm}")
```

---

### 3. `KeyError`

**What it means:** You looked up a key in a dictionary (`dict`), and that key does not exist.

```text
Traceback (most recent call last):
  File "example.py", line 2, in <module>
    print(can_ids["intake"])
KeyError: 'intake'
```

**How to fix it:** Check the exact spelling and capitalization of the key, or use `.get(key, default)` when a key might be missing.

```py
can_ids = {"drive_fl": 1, "drive_fr": 2, "shooter": 10}

# Safe lookup: returns None (or a default) instead of crashing
intake_id = can_ids.get("intake", -1)
print(f"Intake CAN ID: {intake_id}")
```

---

### 4. `IndexError`

**What it means:** You tried to access a list item at an index that is out of range. Remember that Python lists are **0-indexed**: a list of length `3` only has valid indices `0`, `1`, and `2`.

```text
Traceback (most recent call last):
  File "example.py", line 2, in <module>
    motors = ["front_left", "front_right", "back_left", "back_right"]
    print(motors[4])
IndexError: list index out of range
```

**How to fix it:** Check `len(your_list)` before indexing, or loop directly over the items with `for motor in motors:` instead of using indices.

```py
motors = ["front_left", "front_right", "back_left", "back_right"]

# Last valid index is len(motors) - 1 (or use -1)
print(motors[3])
print(motors[-1])
```

---

### 5. `IndentationError`

**What it means:** Python uses indentation (spaces) to group code blocks, and your spacing does not line up—or you forgot to indent after a colon (`:`).

```text
  File "example.py", line 3
    return True
    ^
IndentationError: expected an indented block after function definition on line 2
```

**Common causes:**
- Forgetting to indent the body of a `def`, `class`, `if`, `for`, or `while` block.
- Mixing tabs and spaces in the same file (configure your editor to always insert 4 spaces per Tab).

```py
def is_ready(voltage):
    if voltage > 12.0:
        return True
    return False

print(is_ready(12.4))
```

---

## Bite 3: The 3 Most Common RobotPy Errors

### 1. Forgetting `super().__init__()`

In RobotPy 2027, subsystems inherit from `commands2.Subsystem` and commands inherit from `commands2.Command`. Both base classes run important setup inside their own `__init__()` (registering with the `CommandScheduler`, initializing C++ bindings, etc.).

If you write `__init__` in your subclass and forget `super().__init__()`, RobotPy crashes as soon as the scheduler touches your subsystem or command:

```text
Traceback (most recent call last):
  File "robotcontainer.py", line 18, in __init__
    self.intake = IntakeSubsystem()
  File "subsystems/intake.py", line 8, in __init__
    self.set_default_command(...)
TypeError: __init__(): must call super().__init__() first
```

**Always call `super().__init__()` as the very first line of `__init__`:**

```py,norepl
from commands2 import Command, Subsystem


class IntakeSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()  # Required! Initializes the Subsystem base class
        self.speed = 0.0


class RunIntake(Command):
    def __init__(self, intake: IntakeSubsystem) -> None:
        super().__init__()  # Required! Initializes the Command base class
        self.intake = intake
        self.add_requirements(self.intake)
```

---

### 2. Calling `self.oi.driver_y()` Instead of Passing `self.oi.driver_y`

Commands like `DriveCommand` need to read the joystick **every 20 ms** inside `execute()`. To do that, `RobotContainer` passes a **function** (a callable, like `self.oi.driver_y`) into the command—*without* parentheses.

If you accidentally add `()`, you call `self.oi.driver_y()` **once** when the robot boots up, passing a single frozen `float` (like `0.0`) instead of a function. When the command later tries to call `self.forward_input()`, Python crashes:

```text
Traceback (most recent call last):
  File "commands/drive_command.py", line 16, in execute
    forward = self.forward_input()
TypeError: 'float' object is not callable
```

Look closely at the parentheses when constructing the command:

```py,norepl
# WRONG: calls driver_y() once at startup and passes a float (e.g. 0.0)
self.drive.set_default_command(
    DriveCommand(self.drive, self.oi.driver_y())
)

# RIGHT: passes the function itself so DriveCommand can call it every 20 ms
self.drive.set_default_command(
    DriveCommand(self.drive, self.oi.driver_y)
)
```

And inside `DriveCommand`, you *do* use parentheses inside `execute()` to get the latest joystick value:

```py,norepl
from typing import Callable
from commands2 import Command


class DriveCommand(Command):
    def __init__(self, drive, forward_input: Callable[[], float]) -> None:
        super().__init__()
        self.drive = drive
        self.forward_input = forward_input
        self.add_requirements(self.drive)

    def execute(self) -> None:
        # Now we call it! Gets a fresh float every 20 ms loop
        forward = self.forward_input()
        self.drive.arcade_drive(forward, 0.0)
```

---

### 3. Subsystem Requirement Conflicts

Every command that controls a subsystem must declare it with `self.add_requirements(self.subsystem)`. That tells the `CommandScheduler`: *"Only one command may control this subsystem at a time."*

Two kinds of bugs happen around requirements:

1. **Unexpectedly cancelling another command:** If `DriveCommand` requires `self.drive` and you schedule `DriveToTag` (which also requires `self.drive`), the scheduler **cancels** `DriveCommand` immediately so they don't fight over the motors. If a command mysteriously stops running as soon as another button is pressed, check whether both commands require the same subsystem.
2. **Forgetting `add_requirements`:** If you forget `self.add_requirements(self.drive)` in `DriveToTag`, *both* `DriveCommand` and `DriveToTag` run at the same time—sending conflicting motor outputs every 20 ms and making the robot twitch or ignore your command.

```py,norepl
class DriveToTag(Command):
    def __init__(self, drive) -> None:
        super().__init__()
        self.drive = drive
        # Tells CommandScheduler to pause/cancel any other command using self.drive
        self.add_requirements(self.drive)
```

---

## Bite 4: A Quick Debugging Checklist

When you hit a bug you don't immediately recognize, walk through these four steps:

1. **Read the traceback bottom-to-top.** Find the exception type, the message, and the lowest frame in *your* code.
2. **Inspect the actual values.** Add a temporary `print(f"{var=}")` (or log it with PyKit's `Logger.record_output("Debug/var", var)`) right before the crashing line. Half of all bugs are a variable being `None`, `0`, or a different type than you assumed.
3. **Check `snake_case` and 2027 APIs.** If an `AttributeError` pops up on a WPILib or `commands2` object, verify the RobotPy 2027 method name—2027 moved remaining APIs to `snake_case` and removed legacy classes like `SubsystemBase` and `SmartDashboard`.
4. **Read the official docs:**
   - [Python Tutorial: Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
   - [RobotPy Documentation](https://robotpy.readthedocs.io/)
   - [WPILib Command-Based Programming](https://docs.wpilib.org/en/stable/docs/software/commandbased/index.html)

{{#authors lmaxwell24}}
