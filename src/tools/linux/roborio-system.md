# Robot Linux Internals (SystemCore & roboRIO)

FRC robot controllers—**SystemCore** (WPILib 2027+) and legacy **roboRIO** (NI Linux Real-Time)—run embedded Linux under the hood. Knowing where your code and `.wpilog` files live on the robot makes competition pit debugging much faster.

## System Overview

```mermaid
graph TD
    A[Robot Controller - SystemCore / roboRIO] --> B[Embedded Linux OS]
    B --> C[WPILib Startup & HAL]
    B --> D[SSH / Network Stack]
    B --> E[USB Flash Drive - /U/logs]

    C --> F["Python 3.12+ Runtime (/home/lvuser/py)"]
    C --> G["CAN / CANivore / DIO / PWM"]
```

- **Robot code directory:** `/home/lvuser/py/` (deployed by `robotpy deploy`).
- **Primary `.wpilog` USB mount:** `/U/logs/` (when a FAT32/ext4 USB drive is plugged in).
- **Fallback `.wpilog` directory:** `/home/lvuser/pyLogs/` (when no USB drive is detected—watch disk space!).

---

## How `robotpy deploy` Works

When you run `uv run robotpy --main src/robot.py deploy`, RobotPy does **not** just `scp` one file:
1. Checks that Python and all required RobotPy/vendor wheels (`.whl`) from `pyproject.toml` are installed on the controller (uploading cached wheels from your laptop if needed).
2. Copies your `src/` files and `deploy/` folder into `/home/lvuser/py/`.
3. Writes `deploy.json` (Git branch, commit hash, deploy user/date—which PyKit logs into every `.wpilog`!).
4. Restarts the robot program cleanly so the new code takes effect.

> **Never install packages manually on the robot with `pip install` at competition!** Always declare dependencies in `pyproject.toml`, cache them while online (`uv run robotpy installer download`), and deploy with `uv run robotpy --main src/robot.py deploy`.

---

## Connecting via SSH

SSH gives you a terminal directly inside the robot controller for checking USB drives, reading crash logs, or verifying network interfaces:

```bash
# Connect over mDNS (USB or radio/field)
ssh admin@roborio-1757-frc.local

# Connect directly by IP
ssh admin@172.22.11.2     # Direct USB-C / USB-B tether
ssh admin@10.17.57.2      # Team 1757 robot Ethernet / radio static IP
```

Default FRC controller `admin` login uses an empty password unless your team set one. *(Tip: set up an SSH key in [System Administration](./system-admin.md) so you aren't prompted every time.)*

---

## Useful Pit Diagnostic Commands (Run Inside SSH)

### 1. Check USB Drive & Disk Space (Very Common Pit Check!)
If `RobotContainer` raises the `"No USB Drive in robot!"` alert, SSH in and check `/U` and disk usage:

```bash
# Check mounted drives and free space
df -h

# Verify /U/logs exists and check recent .wpilog files
ls -lh /U/logs/
ls -lh /home/lvuser/pyLogs/

# Check disk usage of /home/lvuser
du -sh /home/lvuser/*
```

### 2. Inspect Deployed Code & Python Processes

```bash
# See what code is currently deployed
ls -la /home/lvuser/py/
cat /home/lvuser/py/deploy.json

# Check if Python robot code is running and how much CPU/RAM it uses
ps aux | grep python
top
```

### 3. Check Network Interfaces & CAN / Kernel Messages

```bash
# Show IP addresses (verify eth0 / usb0)
ip addr show

# Check recent kernel messages (useful if a USB drive or CANivore disconnected)
dmesg | tail -n 30

# Check system logs
tail -n 50 /var/log/messages
```

### 4. Copy Logs Off the Robot via `scp`
If you don't want to pull the USB stick (or logs fell back to `/home/lvuser/pyLogs/`):

```bash
# Run on your LAPTOP to download logs to a local folder
scp -r admin@roborio-1757-frc.local:/home/lvuser/pyLogs ./downloaded_logs/
```

---

## Best Practices

1. **Always check `df -h` before matches** if logs ever fell back to internal flash (`/home/lvuser/pyLogs`)—filling internal storage can prevent deploys and crash robot code.
2. **Use `deploy.json` metadata via PyKit** so you always know which Git branch/hash generated a `.wpilog`.
3. **Avoid editing files directly on the robot** inside `/home/lvuser/py/`—any hotfix there will be overwritten on the next `robotpy deploy`. Always edit in Git and redeploy!

## Official Documentation

- [WPILib roboRIO / SystemCore Imaging & Networking](https://docs.wpilib.org/)
- [RobotPy Deployment Guide](https://robotpy.readthedocs.io/en/stable/install/robotpy.html)
