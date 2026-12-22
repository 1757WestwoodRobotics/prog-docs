# Development Tools on Linux for FRC

This page covers practical daily workflows using **Git**, **`lazygit`**, **Bash**, and **SSH** when developing and deploying RobotPy code.

*(New to version control? Start with the full beginner guide in [Git & GitHub](../git.md).)*

## Git & `lazygit` Quick Workflow

### One-Time Git Identity Setup

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

### Feature Branch Workflow

```bash
# Download the repo and sync Python environment
git clone https://github.com/1757WestwoodRobotics/2027-Biocore.git
cd 2027-Biocore
uv sync

# Create a feature branch before making changes
git switch -c intake-subsystem

# Stage, commit, and push to GitHub
git add src/subsystems/intake.py
git commit -m "Add intake subsystem and IO"
git push -u origin intake-subsystem
```

### `lazygit`: Interactive Terminal UI for Git

Instead of typing long `git` commands, run `lazygit` inside VS Code's terminal to view diffs, stage lines, switch branches, and resolve conflicts visually:

```bash
# Install on Linux
sudo apt install lazygit      # Debian / Ubuntu
sudo pacman -S lazygit        # Arch Linux

# Run inside any Git repository
lazygit
```

## Bash Basics You'll Use Often

```bash
# Navigate and list files
pwd
ls -la
cd src/subsystems

# Search the codebase quickly (ripgrep or grep)
rg -n "CANIVORE_BUS" src/
grep -rn "CANIVORE_BUS" src/

# Run format/lint checks and simulation
uv run black --check src && uv run pylint src && uv run mypy src
uv run robotpy --main src/robot.py sim
```

### Helpful Aliases (`~/.bashrc` or `~/.zshrc`)

```bash
alias gs='git status'
alias lg='lazygit'
alias rsim='uv run robotpy --main src/robot.py sim'
alias rdep='uv run robotpy --main src/robot.py deploy'
```

## SSH: Connecting to the Robot Controller

```bash
# Connect via mDNS (USB or radio)
ssh admin@roborio-1757-frc.local

# Alternative IPs
ssh admin@172.22.11.2     # USB tether
ssh admin@10.17.57.2      # Team 1757 Ethernet / radio static IP

# Copy logs from the robot to your laptop
scp -r admin@roborio-1757-frc.local:/U/logs ./match_logs/

# Run a single diagnostic command without opening an interactive shell
ssh admin@roborio-1757-frc.local "df -h && ls -lh /U/logs"
```

## Team Collaboration Tips

- Commit small, logical changes with clear messages.
- Test changes in `uv run robotpy --main src/robot.py sim` and run `black`/`pylint`/`mypy` before opening a Pull Request.
- Pull from `main` frequently so merge conflicts stay small.
