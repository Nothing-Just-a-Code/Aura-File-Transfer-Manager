<div align="center">

<img width="72" height="72" alt="Aura File Transfer Manager 4 Icon" src="https://github.com/user-attachments/assets/95b2e590-e0a7-4b0c-b7a7-11e3a5b393b3" />

# Aura File Transfer Manager

**Move your files faster, safer, and with complete peace of mind.**

A modern, easy-to-use replacement for the default Windows file copier — built for anyone who moves large videos, photos, backups, or everyday folders and wants every transfer to finish quickly and arrive intact.

[![Downloads](https://img.shields.io/github/downloads/Nothing-Just-a-Code/Aura-File-Transfer-Manager/total?style=for-the-badge&color=6E2BF5)](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager/releases)
[![Release](https://img.shields.io/github/v/release/Nothing-Just-a-Code/Aura-File-Transfer-Manager?include_prereleases&style=for-the-badge&color=3B82F6)](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager/releases)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0F172A?style=for-the-badge&logo=windows)](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager)

<br />

<img width="4000" height="2180" alt="Aura File Transfer Manager Banner" src="https://github.com/user-attachments/assets/246afcad-009e-436d-91a1-a78adbbbc771" />

</div>

---

## Why Switch from Default Windows Copy?

The built-in Windows copier gets the job done for small files — until something goes wrong. A single locked file stops everything, disconnecting a drive forces you to start over from 0%, and there is no way to be sure your copied files arrived without silent corruption.

| Feature | Default Windows Copy | Aura File Transfer Manager |
| :--- | :---: | :---: |
| Pause and resume anytime (even after a restart) | Very limited | **Yes — picks up right where it stopped** |
| Checks that copied files aren't corrupted | No | **Yes — automatic integrity checks** |
| Automatically removes damaged copies | No | **Yes — self-healing protection** |
| Skips files you already have (even with different names) | No | **Yes — smart duplicate skipping** |
| Queue multiple separate transfers back-to-back | No | **Yes — with easy reordering** |
| Limit transfer speed so your PC stays smooth | No | **Yes — custom limit & Eco Mode** |
| Built-in duplicate file finder (safe Recycle Bin cleanup) | No | **Yes** |
| Check free space before starting | Sometimes | **Yes — warns up front** |
| Auto-retry if a USB or network drive briefly disconnects | No | **Yes** |
| Actions when finished (Eject USB, Sleep, Shut Down) | No | **Yes** |
| Transfer history with CSV & JSON reports | No | **Yes** |

---

## Everything Aura Can Do for You

### ⚡ Faster, Smoother Transfers
- **Writes straight to your drive** — Choose **Normal**, **Turbo**, or **Direct I/O** mode. Direct I/O sends data straight to your storage drive without filling up your computer's memory, keeping big copies fast and your PC responsive. *(If a drive or network folder doesn't support it, Aura switches automatically so your copy never fails.)*
- **Reads and writes at the same time** — Moves data in a smooth continuous flow so both your source and destination drives work efficiently together.
- **Transfers multiple files at once** — Moves up to 10 files at the same time on fast SSDs, while automatically slowing down on older hard drives and USB sticks so they don't choke or freeze your PC.
- **Instant moves on the same drive** — Moving a folder within the same drive finishes instantly without wasting time rewriting data. *(On supported modern Windows drives, duplicates can also finish almost instantly.)*
- **Speed Limit & Eco Mode** — Copying a huge backup while gaming, editing, or watching a movie? Set a speed cap or flip on **Eco Mode** (calm 25 MB/s limit) to keep everything else buttery smooth. Turn Eco Mode off and your previous speed limit comes right back.

### 🛡️ Know Every File Arrived Safely
- **Automatic corruption checks** — Aura checks your files as they copy so you know nothing was damaged along the way:
  - **BLAKE3 *(Recommended Default)*** — Fast *and* ultra-secure. Great for almost every drive and transfer.
  - **xxHash3** — Even lighter and faster for simple everyday checks *(Aura gently explains the security difference whenever you pick it)*.
  - **SHA-256** — Included for checking downloads or working with standard `.sha256` checksum files.
- **Choose how deeply to check**
  - **On the Fly *(Default)*** — Verifies files while copying with no extra waiting time.
  - **Read-Back** — Re-reads every copied file straight back from the destination drive to be 100% certain the bits landed safely. Perfect for important backups, memory cards, and older USB drives.
  - **Off** — Skips checking when you only care about raw speed.
- **Self-healing protection** — If a file ever fails verification, Aura removes the damaged copy automatically so you are never stuck with a silently broken file — and when moving files, it **never deletes your original** until the new copy is safely verified.
- **Standalone Verify & Checksums tool** — Not copying right now? Check any single downloaded file's fingerprint, create a safety checklist for an entire backup folder, or drag-and-drop a saved checklist straight onto Aura to spot corrupted or missing files months later.

### 🧠 Smart Duplicate Skipping & Easy Conflict Choices
- **Atlas Smart Skip** — Remembers files Aura has already verified and skips copying exact duplicates that already exist inside your destination folder — **even if they have a different name** — saving you time and storage space.
- **Skip unchanged files** — Quickly skips files that already exist with the same size and modified date when you're updating a backup folder.
- **Clear conflict decisions** — When a file with the same name is already there, Aura shows both files side by side (size, date, and location) so you can choose to **Overwrite**, keep **If Newer**, **Rename** (keep both), **Skip**, or **Cancel** — with a handy **Apply to all** switch so you only have to answer once.
- **Built-in Duplicate Finder** — Scan any folder to find identical files wasting space (even if they were renamed), see which copy to keep, and safely send extras to the **Windows Recycle Bin**.

### 🔒 Built to Handle Real-World Mistakes
- **Checks free space first** — Warns you *before* starting if the destination drive doesn't have enough room, instead of failing halfway through.
- **True pause and resume** — Pause any transfer whenever you want (your speed, timer, and time remaining pause cleanly with it) and pick up later — even after closing the app or restarting your PC. Huge interrupted files resume from where they stopped instead of starting over from zero.
- **Auto-retry for shaky drives** — If a USB drive, external hard drive, or shared folder briefly hiccups or is temporarily busy, Aura automatically retries instead of giving up right away.
- **Skip junk automatically** — Built-in exclude filters keep temporary clutter out of your backups (easy to customize in Settings).
- **Handles tricky Windows paths safely** — Works smoothly with very long folder paths, read-only files, original dates and file attributes, and prevents endless folder loops.
- **No leftover clutter** — Automatically clears temporary files it no longer needs when you close the app, keeping your drives tidy while safely keeping anything needed to resume unfinished transfers.

### 🖥️ Fits Naturally into Windows
- **Right-click Copy, Move & Paste** — Enable right-click integration in one toggle (no administrator prompt needed) to see **Copy with Aura 4**, **Move with Aura 4**, and **Paste with Aura 4** on files, folders, inside folders, and on your Desktop. Aura even understands whether you pressed **Copy (`Ctrl+C`)** or **Cut (`Ctrl+X`)**.
- **Paste & drag-and-drop right inside Aura** — Press `Ctrl+V` anywhere inside Aura or drag files and folders straight onto the window.
- **One-click Drive Strip** — See all your connected SSDs, hard drives, and USB drives with how much free space is left. Click any drive to pick it as your destination instantly.
- **Queue multiple jobs** — Already copying one folder? Start another and Aura queues it neatly behind the first — reorder or remove waiting jobs with a click.
- **Saved Presets** — Save your favorite recurring transfers (like *Camera Card → Backup Drive*) and load them anytime in one click.
- **Actions when finished** — Have Aura **Play a Sound**, **Open the Folder**, **Safely Eject your USB drive**, **Put your PC to Sleep**, or **Shut Down** automatically *(with a 30-second cancel window so nothing catches you off guard)*.
- **Lives quietly in the system tray** — Optionally minimize big transfers to the tray and get a Windows notification the moment your files are done.

### ✨ Clean, Modern & Easy to Use
- **Light & Dark Mode** — A calm, clutter-free, rounded design with soft visual status indicators and a smooth live speed chart so you always know how your transfer is going at a glance.
- **Clean custom popups** — No jarring old Windows dialogs — every alert, confirmation, conflict prompt, and update message matches Aura's clean look.
- **History & Reports** — Review every past transfer with date, mode, size, and status. Export detailed **CSV** or **JSON** reports with one click, clear history whenever you want (with a safety confirmation), and resume any interrupted job directly from History.
- **Built-in Update Checker** — Check for new releases right from Settings and view release dates and notes before downloading.
- **One-click Reset Defaults** — Experiment freely with settings and reset back to safe recommended defaults anytime without losing your history, Atlas records, or saved presets.

---

## System Requirements

| Requirement | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit) | Windows 11 (64-bit) |
| **Processor** | Dual-core 2.0 GHz | Quad-core or faster |
| **Memory (RAM)** | 4 GB | 8 GB or more |
| **Storage Space** | 150 MB free for the app | 500 MB+ (plus room for your files) |
| **Screen Resolution** | 1024 × 720 | 1280 × 800 or higher |
| **Account Type** | Standard Windows user *(no admin needed)* | Standard Windows user |

> **Tip for Windows 11 users:** After turning on the right-click menu in Settings, you'll find **Copy / Move / Paste with Aura 4** under **Show more options** (or by pressing `Shift + Right-Click`).

---

## Privacy First

- **Everything stays on your PC.** Your settings, history, saved presets, and Atlas records are stored locally in your Windows user folder.
- **No tracking, no ads, no accounts.** The only time Aura connects to the internet is when *you* click **Check Updates** in Settings.

---

<div align="center">

### Ready to upgrade how you move files?

**[Download the Latest Release](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager/releases)**

**Aura File Transfer Manager** — Fast, safe, and effortless file transfers.  
Created by **[Nothing-Just-a-Code](https://github.com/Nothing-Just-a-Code)**

</div>
