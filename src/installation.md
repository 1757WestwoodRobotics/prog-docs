# Day-1 Setup & Installation

Before you can write robot code, test a subsystem in simulation, or deploy to the robot, your laptop needs a shared set of tools. On Team 1757, every programmer uses the same workflow so code that runs on one student's laptop runs identically on everyone else's—and on the robot itself.

```mermaid
flowchart LR
    A["Step 1: VS Code (Editor)"] --> B["Step 2: Git (Version Control)"]
    B --> C["Step 3: uv (Python & Packages)"]
    C --> D["Step 4: Clone Repo & uv sync"]
    D --> E["Step 5: Drive & Debug Tools"]
    E --> F["Step 6: uv run robotpy --main src/robot.py sim"]
```

Follow the bites below in order. Whether you are on **Windows**, **macOS**, or **Linux**, you will be able to run the 2027 robot simulator by the end of this page.

---

## Bite 1: Install VS Code (Your Code Editor)

**Why:** You *could* edit Python files in Notepad or TextEdit, but **Visual Studio Code (VS Code)** gives you syntax highlighting, autocomplete for RobotPy `2027` APIs, an integrated terminal, and built-in Git tools in one window.

### Install VS Code

- **Windows:**
  ```powershell
  winget install Microsoft.VisualStudioCode
  ```
  Or download the installer from [code.visualstudio.com](https://code.visualstudio.com/). During setup, check **"Add to PATH"**.
- **macOS:**
  ```bash
  brew install --cask visual-studio-code
  ```
  Or download from [code.visualstudio.com](https://code.visualstudio.com/) and drag **Visual Studio Code.app** into **Applications**.
- **Linux (Ubuntu / Debian):**
  Download the `.deb` package from [code.visualstudio.com](https://code.visualstudio.com/) and install it:
  ```bash
  sudo apt install ./code_*.deb
  ```

### Recommended Extensions

Open VS Code, click the **Extensions** icon on the left sidebar (`Ctrl+Shift+X` on Windows/Linux, `Cmd+Shift+X` on macOS), and install:

1. **Python** (`ms-python.python`) — Python language support and test integration.
2. **Pylance** (`ms-python.vscode-pylance`) — Fast type checking and autocomplete for RobotPy & PyKit.
3. **Black Formatter** (`ms-python.black-formatter`) — Keeps code formatting consistent across the team.

---

## Bite 2: Install Git (Version Control)

**Why:** Git tracks every change to our codebase and lets you collaborate with teammates on GitHub without overwriting each other's work. If you are new to Git concepts like commits, branches, and Pull Requests, read our [Git & GitHub guide](./tools/git.md) right after installing it.

### Install Git

- **Windows:**
  ```powershell
  winget install Git.Git
  ```
  Or download from [git-scm.com](https://git-scm.com/downloads/win). Accept the default options.
- **macOS:**
  ```bash
  brew install git
  ```
  *(If you don't have Homebrew yet, running `git --version` in Terminal will prompt macOS to install Apple's Command Line Tools, which also includes `git`.)*
- **Linux (Ubuntu / Debian):**
  ```bash
  sudo apt update && sudo apt install -y git
  ```

### Configure Your Name & Email

Open a terminal in VS Code (`Ctrl+` ` / `Cmd+` `) and tell Git who you are (use the same email as your GitHub account):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Verify it works:

```bash
git --version
```

---

## Bite 3: Install `uv` (Python & Dependency Manager)

**Why:** RobotPy `2027` requires **Python 3.12+** and dozens of exact package versions (`wpilib`, `robotpy-pykit`, `phoenix6`, `pytest`, etc.) listed in `pyproject.toml`. Instead of manually downloading Python installers and fighting `pip` virtual environments, Team 1757 uses **[uv](https://docs.astral.sh/uv/)**. `uv` automatically downloads the right Python version, creates an isolated `.venv` folder for each project, and installs every dependency in seconds.

### Install `uv`

- **Windows (PowerShell):**
  ```powershell
  winget install --id=astral-sh.uv -e
  ```
  *(Or via Astral's installer: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`)*
- **macOS (Homebrew or `curl`):**
  ```bash
  brew install uv
  ```
  Or with `curl`:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Linux:**
  Check your distribution's system package repository first (`uv` is packaged on many modern distros, e.g., `sudo pacman -S uv` on Arch, or via `apt` / `dnf` where available). If it isn't in your distro's repos, install via Astral's installer:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```

**Important:** Close and reopen your VS Code terminal (or restart VS Code) after installing `uv` so your shell picks up the updated `PATH`. Then verify:

```bash
uv --version
```

---

## Bite 4: Clone a Team 1757 Repo & Run `uv sync`

**Why:** All of our robot code lives on GitHub under [1757WestwoodRobotics](https://github.com/1757WestwoodRobotics). Cloning downloads the repository to your laptop, and `uv sync` reads `pyproject.toml` and `uv.lock` to build your local Python environment.

### Step 1: Pick a Folder and Clone

Create a clean workspace folder (for example `Documents/FRC`) and clone our 2027 reference robot project, `2027-Biocore`:

```bash
mkdir -p ~/Documents/FRC
cd ~/Documents/FRC
git clone https://github.com/1757WestwoodRobotics/2027-Biocore.git
cd 2027-Biocore
```

*(If you are working on a different Team 1757 repository, swap `2027-Biocore` for that repo's URL.)*

### Step 2: Open the Folder in VS Code

```bash
code .
```

The `code` command launches VS Code, and `.` means "the current directory"—so `code .` opens your newly cloned `2027-Biocore` folder directly as a VS Code workspace.

### Step 3: Run `uv sync`

Inside VS Code's integrated terminal (`Ctrl+` ` / `Cmd+` `), run:

```bash
uv sync
```

`uv` will:
1. Download Python `>=3.12` if you don't already have it.
2. Create a `.venv` folder inside the project.
3. Install `wpilib`, `robotpy-pykit`, `phoenix6`, `pytest`, `black`, `mypy`, and `pylint` at the exact locked versions.

> **Tip:** Whenever you pull new changes from GitHub (`git pull`) and someone updated `pyproject.toml`, run `uv sync` again to stay in sync.

---

## Bite 5: Install FRC Companion Tools

Robot code doesn't live in a vacuum—you need dashboard and log-replay tools alongside VS Code.

| Tool | What It Does | Supported OS | Link |
|---|---|---|---|
| **AdvantageScope** | Views live telemetry and replays `.wpilog` files recorded by PyKit (`Logger`) in 2D/3D | Windows, macOS, Linux | [AdvantageScope Docs](https://docs.advantagescope.org/) |
| **Elastic** | Customizable Driver Station dashboard for viewing alerts, camera feeds, and autonomous choosers | Windows, macOS, Linux | [Elastic Releases](https://github.com/Gold872/elastic-dashboard/releases) |

### How to Install Each Tool

1. **AdvantageScope:** Download the latest installer for Windows (`.exe`), macOS (`.dmg`), or Linux (`.AppImage` / `.deb`) from the [AdvantageScope GitHub Releases](https://github.com/Mechanical-Advantage/AdvantageScope/releases). AdvantageScope is essential for inspecting PyKit logs and visualizing our swerve drivetrain in 3D.
2. **Elastic:** Download the latest release for your OS from [Elastic GitHub Releases](https://github.com/Gold872/elastic-dashboard/releases). During simulation or matches, Elastic connects over NetworkTables 4 (`ntcore`) to show `LoggedNetworkChooser` auto modes and `wpiutil.Alert` warnings.

---

## Bite 6: Run `uv run robotpy --main src/robot.py sim` for the First Time

**Why:** You don't need a physical robot to test your code! RobotPy includes a physics and Driver Station simulator (`robotpy --main src/robot.py sim`) so you can drive the virtual robot, test commands, and check PyKit telemetry right from your laptop.

From inside your cloned repo (`2027-Biocore`), run:

```bash
uv run robotpy --main src/robot.py sim
```

The **RobotPy Simulation GUI** window will open. Try your first simulated drive:

1. In the **Robot State** panel (top-left), click **Teleoperated** (or **Autonomous**) to enable the simulated robot.
2. If you have an Xbox/PS controller plugged in, drag it from **System Joysticks** into **Joystick 0** in the **Joysticks** panel—or drag **Keyboard 0** into **Joystick 0** to drive with your keyboard.
3. Open **AdvantageScope** and click **File → Connect to Simulator** to watch live PyKit telemetry stream in real time.
4. When you are done, close the Simulation GUI window (or press `Ctrl+C` in the terminal).

### Quick Sanity Check (Run Tests)

Run the project's test suite to confirm everything is wired up cleanly:

```bash
uv run pytest
```

If all tests pass, your laptop is 100% ready for 2027 robot development!

---

## Troubleshooting Day-1 Snags

- **`uv: command not found` after installing:** Restart VS Code completely so your terminal reloads your system `PATH`.
- **`git` asks for a password on `git push`:** GitHub no longer accepts account passwords in the terminal. Follow the [Git & GitHub guide](./tools/git.md) or sign in via VS Code's **Source Control** sidebar (it opens your browser to authenticate automatically).
- **Missing C++ runtime on Windows:** If `robotpy --main src/robot.py sim` complains about a missing DLL on Windows, install the latest [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).
- **Simulation window freezes or won't close:** Press `Ctrl+C` in the VS Code terminal to stop the simulation process cleanly.

---

## Next Steps

- Learn our Git workflow in [Git & GitHub](./tools/git.md).
- Brush up on Python fundamentals in [Python](./tools/python/README.md).
- Read the [RobotPy Docs](https://robotpy.readthedocs.io/) and [PyKit](https://github.com/1757WestwoodRobotics/PyKit) to see how Team 1757 structures subsystems and logging.

{{#authors lmaxwell24}}
