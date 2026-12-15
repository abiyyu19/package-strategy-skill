---
name: package-strategy
description: Choose the right package manager (Homebrew, NPM, or native OS package manager) before installing any CLI tool, runtime, or system utility. MUST be read before installing packages.
---

# Package Management Strategy (Cross-Platform)

Evaluate and select the cleanest, most isolated, and OS-appropriate installation channel before installing any new package, then explain the rationale to the user.

## 1. Priority Order

1. **Homebrew (`brew`) — First Choice (Linux & macOS)**
   - Use `brew` for modern CLI tools, runtimes, and utilities whenever available and practical.
   - Rationale: Provides newer versions than default OS repositories and stays isolated in the Homebrew prefix without polluting system directories.

2. **NPM (`npm install -g <pkg>`) — Node.js Ecosystem (Cross-OS)**
   - Use NPM directly when a tool or package is tightly coupled to the Node.js ecosystem (e.g., `pm2`, `serve`, `vite`, `typescript`, or JS/TS project dependencies) or performs/integrates better via NPM.

3. **Native OS Package Manager — System-Level Fallback**
   - Use the native OS package manager only for OS/kernel-level packages, core system daemons (e.g., `nginx`, `ufw`, `fail2ban`), or tools unavailable/suboptimal in Homebrew:
     - **Debian/Ubuntu:** `apt`
     - **RHEL/Fedora:** `dnf`
     - **Arch Linux:** `pacman`
     - **Windows:** `winget` or `scoop`

## 2. Explanation Format

Before running any installation command, briefly state:
- **The tool being installed** and **the selected channel**.
- **The rationale** for choosing that channel over alternatives.
