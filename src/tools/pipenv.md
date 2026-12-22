# PipEnv (Legacy) → `uv`

Older Team 1757 repositories used **`pipenv`** (`Pipfile` and `Pipfile.lock`) to manage virtual environments.

Starting with our 2027 RobotPy projects, Team 1757 has migrated to **[`uv`](https://docs.astral.sh/uv/)** (`pyproject.toml` and `uv.lock`) because it is dramatically faster and integrates cleanly with RobotPy `2027+`.

| Task | Legacy (`pipenv`) | Current (`uv`) |
|---|---|---|
| Install project dependencies | `pipenv install --dev` | `uv sync` |
| Add a package | `pipenv install <pkg>` | `uv add <pkg>` |
| Run a script/tool | `pipenv run python ...` | `uv run python ...` |

See [Python Development Environment](./linux/python-dev.md) for current `uv` instructions.
