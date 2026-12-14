---
name: package-strategy
description: Choose the right package manager (Homebrew, NPM, or native OS package manager) before installing any CLI tool, runtime, or system utility. MUST be read before installing packages.
---

# Package Management Strategy (Cross-Platform)

Evaluasi dan pilih kanal instalasi yang paling stabil, terisolasi, dan sesuai OS sebelum menginstal package baru, lalu jelaskan alasannya kepada user.

## 1. Urutan Prioritas

1. **Homebrew (`brew`) — Prioritas Utama (Linux & macOS)**
   - Gunakan `brew` untuk CLI tools, runtimes, dan utilitas modern kapan pun tersedia dan praktis.
   - Alasan: Versi lebih baru dibanding repositori bawaan OS dan terisolasi di prefix Homebrew tanpa mengotori sistem.

2. **NPM (`npm install -g <pkg>`) — Ekosistem Node.js (Lintas OS)**
   - Gunakan NPM langsung jika tool atau package terikat erat dengan ekosistem Node.js (contoh: `pm2`, `serve`, `vite`, `typescript`, atau dependensi proyek JS/TS) atau memiliki kompatibilitas lebih baik via NPM.

3. **Native OS Package Manager — Fallback Level Sistem**
   - Gunakan package manager bawaan OS hanya untuk package level sistem/kernel, daemon OS inti (misal `nginx`, `ufw`, `fail2ban`), atau tool yang tidak tersedia/optimal di Homebrew:
     - **Debian/Ubuntu:** `apt`
     - **RHEL/Fedora:** `dnf`
     - **Arch Linux:** `pacman`
     - **Windows:** `winget` atau `scoop`

## 2. Format Penjelasan ke User

Sebelum mengeksekusi instalasi, sebutkan secara singkat:
- **Tool yang diinstal** dan **kanal yang dipilih**.
- **Alasan pemilihan** kanal tersebut dibanding opsi lain.
