# Elastic Dashboard

## Why Do We Need Elastic If We Already Have AdvantageScope?

- **AdvantageScope** is the **programmer's microscope**—great for 50 Hz graphs, 3D fields, and post-match log analysis.
- **[Elastic](https://github.com/Gold872/elastic_dashboard/)** is the **driver's cockpit**—clean, readable gauges, match timer, field position, preflight checklists, and warning alerts designed for high-stress competition matches.

```mermaid
graph LR
    A[Robot Code] -->|NT4 Topics| B[Elastic Dashboard]
    A -->|wpiutil.Alert| B
    A -->|/Elastic/SelectedTab| B
    A -->|/Elastic/RobotNotifications| B
```

## Bite 1: Setup & Tabs

1. Install Elastic from [Gold872/elastic_dashboard Releases](https://github.com/Gold872/elastic_dashboard/releases).
2. In Elastic settings, set **Team Number** to `1757` (or `127.0.0.1` for simulation) and select **NT4**.
3. Team 1757 separates layouts into two main tabs:
   - **`PREFLIGHT`**: Battery voltage, CAN device health, USB drive status, and pre-match checks shown in the pit/queue.
   - **`Teleoperated`**: Clean driver view with Field2d pose, swerve widget, and critical alerts shown once the match starts.

---

## Bite 2: Driver Warnings with `wpiutil.Alert`

**Why not just `print("USB drive missing!")`?**
During a loud match or pit rush, nobody is staring at a terminal window. **`wpiutil.Alert`** puts a colored warning banner right on Elastic (and logs it to PyKit) so the drive team sees problems immediately:

```python
from wpiutil import Alert

driver_disconnected = Alert(
    "Alerts",
    "driver-disconnected",
    "Driver controller disconnected (port 0)",
    Alert.Level.MEDIUM,
)
usb_missing = Alert(
    "Alerts",
    "no-usb-drive",
    "No USB Drive in robot!",
    Alert.Level.HIGH,
)

# Inside periodic:
driver_disconnected.set(not driver_controller.get_hid().is_connected())
```

> **Tip:** Cache `Alert` instances in a helper (like `util/alertutil.py`'s `get_or_create_alert`) so unit tests that re-instantiate `RobotContainer` don't create duplicate alert entries.

---

## Bite 3: Auto-Switching Tabs & Notifications (`util/elasticlib.py`)

Team 1757 includes `util/elasticlib.py` so robot code can automatically flip Elastic to `PREFLIGHT` on boot and switch to `Teleoperated` when the Teleop OpMode begins, or send pop-up toast notifications:

```python
from dataclasses import dataclass
from enum import Enum
import json

from ntcore import NetworkTableInstance, PubSubOptions, StringPublisher


class NotificationLevel(Enum):
    INFO = "INFO"
    WARNING = "WARNING"
    ERROR = "ERROR"


@dataclass(slots=True)
class Notification:
    level: NotificationLevel = NotificationLevel.INFO
    title: str = ""
    description: str = ""
    display_time: int = 3000


_publishers: dict[str, StringPublisher] = {}


def _get_publisher(topic_name: str, send_all: bool = False) -> StringPublisher:
    if topic_name not in _publishers:
        topic = NetworkTableInstance.get_default().get_string_topic(topic_name)
        _publishers[topic_name] = topic.publish(
            PubSubOptions(send_all=send_all, keep_duplicates=True)
        )
    return _publishers[topic_name]


def select_tab(tab_name: str) -> None:
    _get_publisher("/Elastic/SelectedTab").set(tab_name)


def send_notification(notification: Notification) -> None:
    _get_publisher("/Elastic/RobotNotifications", send_all=True).set(
        json.dumps(
            {
                "level": notification.level.value,
                "title": notification.title,
                "description": notification.description,
                "displayTime": notification.display_time,
            }
        )
    )
```

```python
# In robot.py after boot:
elasticlib.select_tab("PREFLIGHT")

# In TeleopOpMode.start():
elasticlib.select_tab("Teleoperated")
```

## Official Documentation

- [Elastic Dashboard Documentation](https://frc-elastic.gitbook.io/docs)
- [Elastic GitHub (`Gold872/elastic_dashboard`)](https://github.com/Gold872/elastic_dashboard/)
- [WPILib Alerts Guide](https://docs.wpilib.org/en/stable/docs/software/telemetry/alerts.html)

{{#authors lmaxwell24}}
