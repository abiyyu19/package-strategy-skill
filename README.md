# Package Strategy Skill

A cross-platform Agent Skill that guides AI agents to pick the cleanest package manager (`Homebrew`, `NPM`, or native OS package manager) before installing tools.

## What It Does
- Prioritizes **Homebrew (`brew`)** for modern CLI tools and runtimes on Linux & macOS.
- Uses **NPM (`npm install -g`)** for Node.js ecosystem tools.
- Falls back to **native OS package managers** (`apt`, `dnf`, `pacman`, `winget`/`scoop`) only for OS-level daemons or system packages.
- Explains the chosen channel before running any install command.

## Installation (Antigravity Plugin)
```bash
git clone https://github.com/abiyyu19/package-strategy-skill.git /tmp/package-strategy-skill
agy plugin install /tmp/package-strategy-skill
```

## Standalone Skill (Other Agents)
Copy or symlink `skills/package-strategy` into your agent's skills directory (e.g., `~/.agents/skills/package-strategy`).
