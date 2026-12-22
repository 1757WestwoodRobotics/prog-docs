# pip & Package Management (`uv`)

`pip` is Python's built-in package installer for downloading external libraries (like `wpilib` or `pytest`) from PyPI.

In practice, Team 1757 no longer runs `pip install` directly—we use **[`uv`](https://docs.astral.sh/uv/)** with `pyproject.toml` and `uv.lock`, which manages virtual environments and installs packages orders of magnitude faster while keeping every teammate on identical versions:

```bash
# Create/update the project's .venv from pyproject.toml & uv.lock
uv sync

# Add a new package
uv add wpilib

# Run a command inside the environment
uv run python src/robot.py sim
```

For full setup instructions, see [Python Development Environment](./linux/python-dev.md).
