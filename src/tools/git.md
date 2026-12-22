# Git & GitHub

When multiple students work on the same robot codebase, copying files over USB or naming folders `robot_final_v2_ACTUALLY_WORKS` breaks fast. **Git** solves this by tracking every change as a clean timeline of snapshots—and **GitHub** gives Team 1757 one shared online home for our code.

---

## Bite 1: How Git Works (The 3 Areas)

Think of Git like packing and mailing snapshots of your project:

```mermaid
flowchart LR
    W["Working Folder (Files you edit)"] -->|Stage: git add| S["Staging Area (Next snapshot box)"]
    S -->|Commit: git commit| L["Local Repo (Your laptop's history)"]
    L -->|Push: git push| R["GitHub (Team 1757 shared copy)"]
    R -->|Pull: git pull| L
```

1. **Working Directory:** The normal files open in VS Code. Changes here are *unsaved* in Git history until you commit them.
2. **Staging Area:** A "shopping cart" where you choose *which* modified files belong in your next snapshot (so half-finished experiments can stay out!).
3. **Local Repository (Commits):** A permanent timeline on your laptop. Every **commit** stores who changed what, when, and a short message explaining *why*.
4. **Remote (`origin` on GitHub):** The shared copy on GitHub so teammates can download your work and review it.

### Why Use Branches?
`main` is the "known-working" branch that goes onto the robot. Instead of editing `main` directly and risking breaking everyone else's code, you create a **branch** (like `feature/intake-subsystem`), make commits safely there, and merge back into `main` once tested.

---

## Bite 2: Basic GitHub Rundown

**Git ≠ GitHub:** Git is the version-control program running on your laptop; **GitHub** is the website (`https://github.com/1757WestwoodRobotics`) that hosts shared repositories and lets teammates review changes.

| GitHub Term | What It Means |
|---|---|
| **Repository ("Repo")** | One project folder + its entire Git history (e.g., `2027-BioCore`, `prog-docs`) |
| **Clone** | Downloading a GitHub repo onto your laptop for the first time |
| **Pull / Sync** | Grabbing teammates' new commits from GitHub onto your laptop |
| **Push** | Uploading your branch's commits from your laptop to GitHub |
| **Pull Request (PR)** | A formal request on GitHub asking teammates/leads to review and merge your branch into `main` |
| **Issue** | A tracked to-do item or bug report on GitHub |

**Typical Team 1757 Workflow:**
1. Pull the latest `main` before starting work.
2. Create a branch for your task (`feature/shooter-pid`).
3. Make small commits as you test pieces in simulation.
4. Push your branch to GitHub and open a **Pull Request (PR)** so a teammate can review it before merging into `main`.

---

## Bite 3: Using VS Code's Built-In Git Tooling (Easiest Start)

You don't have to memorize terminal commands to use Git—VS Code has Git built right in:

1. **Open Source Control:** Click the branching icon on the left sidebar (or press `Ctrl+Shift+G` / `Cmd+Shift+G`).
2. **Inspect Changes:** Files show letters next to them:
   - `M` = Modified
   - `U` = Untracked (brand-new file)
   - `D` = Deleted
   Click any file to see a **side-by-side diff** (red = removed lines, green = added lines).
3. **Stage & Commit:**
   - Hover over a file and click **`+`** to stage it (move it into the staging box).
   - Type a short, clear commit message in the box at the top (e.g., `"Add intake beam-break debouncer"`).
   - Click **Commit**.
4. **Switch or Create Branches:** Click the branch name in the **bottom-left corner** of VS Code (`main`) to switch branches or choose **+ Create new branch...**.
5. **Push & Pull:** Click **Publish Branch** (first push) or **Sync Changes** to pull teammates' updates and push yours to GitHub.
6. **Resolve Merge Conflicts Visually:** If two people edited the exact same lines, VS Code highlights the conflict and gives one-click buttons: **Accept Current**, **Accept Incoming**, or **Accept Both**.

---

## Bite 4: `lazygit` (Recommended Fast Terminal UI)

Once you're comfortable with staging and commits, Team 1757 strongly recommends **[lazygit](https://github.com/jesseduffield/lazygit)**—an interactive visual terminal interface you can open right inside VS Code's terminal (`Ctrl+~`):

```bash
lazygit
```

### Why `lazygit` Is Great for Students
- Shows **status, branches, commit log, and diffs** all on one screen—no guessing what state your repo is in.
- Lets you stage individual lines, amend mistakes, stash temporary work, or resolve conflicts interactively without memorizing cryptic flags.

### Quick `lazygit` Keys
| Key | Action |
|---|---|
| `Space` | Stage / unstage the selected file |
| `c` | Write a commit message and commit |
| `P` | Push commits to GitHub |
| `p` | Pull updates from GitHub |
| `n` | Create a new branch |
| `Enter` | Inspect a file's diff or a commit's changes |
| `?` / `q` | Show all shortcuts / Quit |

*(For Linux installation commands and one-time `git config` identity setup, see [Linux Development Tools](./linux/dev-tools.md).)*

---

## Bite 5: Core Terminal Commands (Quick Reference)

If you ever need plain `git` commands in a terminal:

```bash
# 1. One-time setup on a new laptop
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 2. Download a repository
git clone https://github.com/1757WestwoodRobotics/2027-BioCore.git

# 3. Check what changed and create a new branch
git status
git switch -c feature/my-change

# 4. Stage, commit, and push to GitHub
git add src/subsystems/intake.py
git commit -m "Add intake subsystem"
git push -u origin feature/my-change

# 5. Update your local branch with changes from GitHub
git pull
```

## Official Documentation

- [Official Git Documentation & Pro Git Book](https://git-scm.com/doc)
- [VS Code Source Control (Git) Guide](https://code.visualstudio.com/docs/sourcecontrol/overview)
- [GitHub Getting Started & Pull Requests](https://docs.github.com/en/get-started)
- [lazygit GitHub Repository](https://github.com/jesseduffield/lazygit)
