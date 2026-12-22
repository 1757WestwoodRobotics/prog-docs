# Inheritance

Inheritance is a way to form new classes using classes that have already been defined. The new class is
called a derived class (or child class), and the one from which it inherits is called the base class (or
parent class). This allows us to reuse code and create a class hierarchy.

Let's create a `Student` class that inherits from our `Human` class.
```python
class Human:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def say(self, msg):
        print(f"{self.name}: {msg}")

#To inherit, we pass the base class as an argument to the new class

class Student(Human):
    def __init__(self, name, age, student_id):
        # Use super() to call the __init__ method of the parent class (Human)
        super().__init__(name, age)
        self.student_id = student_id # Add a new attribute for the Student class

    #We can also add new methods
    def study(self, subject):
        print(f"{self.name} is studying {subject}.")

#Create an instance of the Student class
student_jane = Student("Jane", 20, "12345")

# student_jane can use methods from the Human class
student_jane.say("Hello!") # => Jane: Hello!

# And it can use its own methods
student_jane.study("Computer Science") # => Jane is studying Computer Science.
print(f"Student ID: {student_jane.student_id}") # => Student ID: 12345

### Overriding Methods

# You can also override methods from the parent class to provide a specific implementation for the child class.
class Student(Human):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id

    # Override the say method from the Human class
    def say(self, msg):
        print(f"Student {self.name} says: {msg}")

student_john = Student("John", 22, "67890")
student_john.say("I have an exam tomorrow.") # => Student John says: I have an exam tomorrow.
```

### Why `super().__init__()` Is Mandatory in RobotPy

In pure Python, forgetting `super().__init__()` might only skip setting a few attributes. In WPILib/RobotPy, classes like `commands2.Subsystem` and `commands2.Command` are Python wrappers around underlying **C++ WPILib objects**.

If you override `__init__` in your own `Subsystem` or `Command` subclass and forget to call `super().__init__()`, that underlying C++ wrapper is never initialized—causing your robot code to crash or fail to register with the `CommandScheduler`:

```py,norepl
from commands2 import Subsystem

class IntakeSubsystem(Subsystem):
    def __init__(self) -> None:
        super().__init__()  # Required! Initializes the underlying C++ Subsystem wrapper
        self.motor_speed = 0.0
```

### Quick Preview: `@dataclass` and `Enum` (Used Heavily in RobotPy)
In RobotPy, you'll frequently see two helpful Python class patterns:
- **`@dataclass`**: Automatically writes `__init__` for classes whose main job is holding data (like `PIDGains` or PyKit `@autolog` inputs).
- **`Enum`**: Defines a fixed set of named choices (like `RobotMode.REAL` / `SIMULATION` / `REPLAY`) so you never mistype strings.

```py
from dataclasses import dataclass
from enum import Enum, auto

class DriveMode(Enum):
    FIELD_RELATIVE = auto()
    ROBOT_RELATIVE = auto()

@dataclass(frozen=True)
class PIDGains:
    p: float
    i: float = 0.0
    d: float = 0.0

gains = PIDGains(p=0.1, d=0.01)
print(gains, DriveMode.FIELD_RELATIVE)
```
{{#authors lmaxwell24}}

