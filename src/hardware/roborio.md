# SystemCore & RoboRIO

Your robot needs a central "brain" to read sensors, run your Python code, talk to motor controllers, and communicate with the Driver Station. Historically, FRC teams used the **RoboRIO** for this role; starting in 2027, teams are transitioning to **SystemCore** alongside RobotPy `2027.1.0+`.

## I/O and Buses

```mermaid
graph TD
    A["SystemCore / RoboRIO"] --> B[CAN Buses]
    A --> C[PWM]
    A --> D[DIO]
    A --> E[Analog]
    A --> F[USB]
    A --> G[Ethernet]

    B --> B1[Motor Controllers]
    B --> B2[Sensors]
    C --> C1[Servos]
    D --> D1[Limit Switches]
    D --> D2[Quadrature Encoders]
    E --> E1[Pressure Sensor]
    F --> F1[Cameras]
    G --> G1[Radio]
```

On SystemCore, CAN ports are explicitly selected using `wpilib.CANPort` (for example, `CANPort.CAN_S0`).

## Step-by-Step: Runtime and Deployment

### Bite 1: Code Entry Point (`RobotBase.main`)
In RobotPy 2027, `wpilib.run(...)` has been removed. Instead, every `robot.py` starts your robot class with `wpilib.RobotBase.main`:

```python
import wpilib


class MyRobot(wpilib.TimedRobot):
    def robot_init(self) -> None:
        pass

    def teleop_periodic(self) -> None:
        pass


if __name__ == "__main__":
    wpilib.RobotBase.main(MyRobot)
```

Notice that RobotPy 2027 uses `snake_case` method names (`robot_init`, `teleop_periodic`) rather than legacy camelCase.

### Bite 2: The 50Hz Control Loop
Your robot code runs in a **50Hz periodic loop** (once every 20 milliseconds). In each cycle, WPILib polls inputs, runs your periodic methods (or active `OpMode` / `Logger` hooks in PyKit), and flushes outputs to hardware.

### Bite 3: Managing & Deploying with `uv`
Modern RobotPy projects use **`uv`** and `pyproject.toml` (replacing `pipenv` and legacy `pyfrc` workflows) to keep Python `>=3.12` dependencies reproducible:

- Install dependencies and sync your environment: `uv sync`
- Run unit tests locally: `uv run pytest`
- Deploy code to the robot: `uv run robotpy --main src/robot.py deploy` (or use the VS Code WPILib extension)

Use `mdbook-repl` here only for quick learning exercises; real robot code is always deployed from your project repository.

## Networking
- **mDNS names:** `roborio-XXXX-frc.local` (or `systemcore-XXXX-frc.local`)
- **Static IP convention:** `10.TE.AM.2`
- **NetworkTables 4 (`ntcore`):** Primary telemetry channel to dashboards (such as AdvantageScope) and coprocessors

## Best Practices
- Keep CAN IDs unique and documented in your constants
- Use brownout-friendly current limits on motor controllers
- Log critical telemetry with PyKit (`Logger` / `@autolog`) for post-match analysis

## Official Documentation
- [WPILib Documentation](https://docs.wpilib.org/)
- [RobotPy Documentation](https://robotpy.readthedocs.io/)

{{#authors lmaxwell24}}
