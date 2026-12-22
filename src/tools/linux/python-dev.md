# Python Development Environment on Linux for FRC

Team 1757 manages RobotPy `2027.1.0+` (Python `>= 3.12`) projects using **`uv`** and **`pyproject.toml`**, with **`black`**, **`pylint`**, and **`mypy`** for code quality.

---

## Bite 1: Why Virtual Environments & `uv`?

Never install RobotPy packages into your system Python (`sudo pip install ...` breaks OS tools and causes version conflicts across seasons). Instead, **`uv`** creates an isolated `.venv/` folder inside each project, resolves dependencies in seconds, and locks exact package versions in `uv.lock` so every teammate's laptop matches.

```mermaid
graph TD
    A[System Python - Don't touch!] --> B[OS Tools]
    C["Project .venv/ (Managed by uv)"] --> D["Python 3.12+"]
    C --> E["wpilib 2027 / pykit / phoenix6"]
    C --> F["black / pylint / mypy"]
```

### Installing `uv`

Check your distribution's system package repository first (`uv` is available in many distro repos, such as `sudo pacman -S uv` on Arch). If it is not in your distro's packages, install via Astral's script:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Setting Up a Robot Project

```bash
# 1. Clone and enter the repository
git clone https://github.com/1757WestwoodRobotics/2027-Biocore.git
cd 2027-Biocore

# 2. Download Python 3.12+ (if needed) and create .venv/ from uv.lock
uv sync

# 3. Verify your environment
uv run python --version
```

### Adding or Updating Packages

```bash
# Add a library to pyproject.toml and uv.lock
uv add robotpy-pykit

# Update locked packages (including RobotPy 2027 prereleases when enabled)
uv lock --upgrade && uv sync
```

### Example `pyproject.toml` (Team 1757 2027 Standard)

```toml
[project]
name = "2027-Biocore"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "black>=25.9.0",
    "mypy>=1.19.1",
    "phoenix6>=26.70.0a2",
    "pylint>=4.0.2",
    "pytest>=9.0.0",
    "robotpy-apriltag>=2027.1.0b1",
    "robotpy-cli>=2027.0.1b2",
    "robotpy-commands-v2>=2027.1.0b1",
    "robotpy-halsim-gui>=2027.1.0b1",
    "robotpy-installer>=2027.1.0b1",
    "robotpy-pykit>=2027.0.0a1",
    "wpilib>=2027.1.0b1",
]

[tool.uv]
prerelease = "allow"

[tool.mypy]
python_version = "3.12"
mypy_path = ["src"]
ignore_missing_imports = true
```

---

## Bite 2: VS Code Setup

Recommended VS Code extensions (`.vscode/extensions.json`):

```json
{
    "recommendations": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-python.black-formatter",
        "ms-python.pylint",
        "ms-python.mypy-type-checker"
    ]
}
```

Recommended `.vscode/settings.json` so VS Code picks `.venv/bin/python` and formats automatically on save:

```json
{
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
    "[python]": {
        "editor.defaultFormatter": "ms-python.black-formatter",
        "editor.formatOnSave": true
    },
    "files.exclude": {
        "**/__pycache__": true,
        "**/.pytest_cache": true,
        "**/.mypy_cache": true
    }
}
```

---

## Bite 3: Code Quality Tools (`black`, `pylint`, `mypy`)

Team 1757 runs three checks before pushing code (in addition to testing in `robotpy sim`):

```bash
# Format code automatically (or --check without modifying files)
uv run black src/
uv run black --check src/

# Lint for bugs, unused imports, and style issues
uv run pylint src/

# Static type-check (catches wrong method names & mismatched types early)
uv run mypy src/
```

---

## Bite 4: Running Simulation, Replay & Deploying

```bash
# Run interactive RobotPy simulation
uv run robotpy --main src/robot.py sim

# Replay a match .wpilog offline with PyKit
LOG_PATH=logs/match_01.wpilog uv run python src/robot.py sim

# Download Python & RobotPy wheels (run while connected to internet!)
uv run robotpy installer download-python
uv run robotpy installer download

# Deploy robot code (when connected to the robot over USB, Ethernet, or Wi-Fi)
uv run robotpy --main src/robot.py deploy
```

> **Competition Pit Tip:** Always run `robotpy installer download` *while you still have internet* before leaving for a competition! At the venue you have no internet, and `robotpy deploy` installs cached packages from your laptop onto the robot controller.

### Helpful Shell Aliases (`~/.bashrc` or `~/.zshrc`)

```bash
alias rsim='uv run robotpy --main src/robot.py sim'
alias rdep='uv run robotpy --main src/robot.py deploy'
alias rcheck='uv run black --check src && uv run pylint src && uv run mypy src'
```

## Troubleshooting

- **"ModuleNotFoundError: wpilib" in terminal:** Prefix commands with `uv run ...` (or activate `source .venv/bin/activate`).
- **Wrong Python selected in VS Code:** Press `Ctrl+Shift+P` → `Python: Select Interpreter` → choose `.venv/bin/python`.
- **Deploy fails offline:** Ensure you ran `uv run robotpy installer download-python` and `download` before disconnecting from Wi-Fi.

## Official Documentation

- [uv Documentation](https://docs.astral.sh/uv/)
- [RobotPy Installation & Deployment](https://robotpy.readthedocs.io/en/stable/install/robotpy.html)
- [Black Formatter](https://black.readthedocs.io/) | [mypy](https://mypy.readthedocs.io/) | [pylint](https://pylint.readthedocs.io/)
