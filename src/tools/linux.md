# Linux for FRC Development

Linux powers both FRC robot controllers (SystemCore / roboRIO) and the development laptops many programmers use. Understanding basic Linux commands, virtual environments, and SSH networking makes it much easier to deploy code, inspect logs, and debug hardware on the robot.

## Why Linux Matters in FRC

```mermaid
graph TD
    A["Development Laptop (Linux / macOS / Windows+WSL)"] -->|uv + robotpy deploy| B["Robot Controller (SystemCore / roboRIO)"]
    A -->|Git + lazygit| C[GitHub Repository]

    B --> D[Linux OS]
    D --> E["Python 3.12+ Runtime"]
    D --> F[WPILib HAL & CAN Drivers]
    D --> G["Logs (/U/logs or /home/lvuser/pyLogs)"]

    A -->|SSH / SCP| B
    B -->|NT4 Telemetry| H[AdvantageScope & Elastic]
```

Learning a handful of Linux skills lets you:
- **Manage isolated Python environments (`uv`)** so everyone on the team runs the exact same RobotPy `2027` packages.
- **Connect over SSH** to check disk space, USB drives, or robot crash logs when a deploy fails.
- **Use fast terminal tools** (`git`, `lazygit`, `grep`/`rg`, `ssh`) right inside VS Code's integrated terminal.

## Pages in This Section

- **[Python Development Environment](./linux/python-dev.md)** — Setting up `uv`, `pyproject.toml`, `black`, `pylint`, `mypy`, and `robotpy` CLI.
- **[Development Tools](./linux/dev-tools.md)** — Practical `git`, `lazygit`, Bash, and SSH shortcuts.
- **[Robot Linux Internals (SystemCore & roboRIO)](./linux/roborio-system.md)** — File layout, USB logging (`/U/logs`), deployment flow, and remote diagnostics.
- **[System Administration](./linux/system-admin.md)** — Permissions (`dialout`), static IPs for radio/robot testing (`nmcli`), SSH keys, and package managers.

## Quick Start Commands

```bash
# Sync Python 3.12+ and RobotPy dependencies with uv
uv sync

# Run simulation on your laptop
uv run robotpy --main src/robot.py sim

# Deploy code to the robot
uv run robotpy --main src/robot.py deploy

# Connect to the robot controller over SSH
ssh admin@roborio-1757-frc.local

# Check network connectivity to the robot
ping roborio-1757-frc.local
```

## Official Documentation

- [WPILib Linux / RobotPy Installation](https://robotpy.readthedocs.io/en/stable/install/robotpy.html)
- [uv Python Package Manager Docs](https://docs.astral.sh/uv/)
