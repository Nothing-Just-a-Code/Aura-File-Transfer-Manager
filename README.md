<div align="center">

<img width="72" height="72" alt="Aura File Transfer Manager 4 Icon" src="https://github.com/user-attachments/assets/95b2e590-e0a7-4b0c-b7a7-11e3a5b393b3" />

# Aura File Transfer Manager 4

**High-integrity Direct I/O file transfer engine built for Windows — faster, safer, and smarter than the default copier.**

[![Downloads](https://img.shields.io/github/downloads/Nothing-Just-a-Code/Aura-File-Transfer-Manager/total?style=for-the-badge&color=6E2BF5)](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager/releases)
[![Release](https://img.shields.io/github/v/release/Nothing-Just-a-Code/Aura-File-Transfer-Manager?include_prereleases&style=for-the-badge&color=3B82F6)](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager/releases)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0F172A?style=for-the-badge&logo=windows)](https://github.com/Nothing-Just-a-Code/Aura-File-Transfer-Manager)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![BLAKE3](https://img.shields.io/badge/Default%20Hash-BLAKE3-10B981?style=for-the-badge)](https://github.com/BLAKE3-team/BLAKE3)

<br />

<img width="4000" height="2180" alt="Aura File Transfer Manager Banner" src="https://github.com/user-attachments/assets/246afcad-009e-436d-91a1-a78adbbbc771" />

</div>

---

## Overview

**Aura File Transfer Manager 4** is a complete ground-up evolution of Aura built on **.NET 10**, **WPF**, **WPF-UI**, and **SQLite (WAL mode)**. It replaces the standard Windows file copier with an overlapped **Direct I/O** engine, **BLAKE3** cryptographic verification, **NTFS File-ID-safe Atlas indexing**, true **mid-file resume**, and a clean, distraction-free interface designed for both everyday users and demanding power workflows.

> Whether you are moving a single ISO, syncing thousands of media assets, or auditing backup drives for bit-rot, Aura gives you complete control without slowing down your PC.

---

## Key Features

### ⚡ High-Performance Transfer Engine
- **Three True I/O Strategies**
  - **Normal** — Overlapped double-buffered `512 KB` sequential transfers using the Windows cache.
  - **Turbo** — Overlapped double-buffered `1–32 MB` sequential transfers optimized for large files.
  - **Direct I/O** — Bypasses the Windows RAM cache entirely using Win32 `FILE_FLAG_NO_BUFFERING | FILE_FLAG_WRITE_THROUGH` and sector-aligned unmanaged buffers (`NativeMemory.AlignedAlloc`), writing directly to storage. Automatically falls back to Turbo on tiny files (`< 64 KB`), network shares, or unsupported volumes.
- **Overlapped Double-Buffered Pipeline** — Reads chunk `N+1` while hashing and writing chunk `N` simultaneously to keep source and destination drives saturated without random disk seeking.
- **Drive-Aware Parallelism** — Transfers up to **10 files concurrently**, automatically clamping concurrency on HDDs, removable drives, and same-physical-disk transfers to prevent head thrashing.
- **Same-Volume Instant Move** — Atomic rename when moving files within the same volume (zero bytes rewritten).
- **ReFS Block Cloning** — Zero-copy duplication on Windows ReFS / Dev Drive volumes via `FSCTL_DUPLICATE_EXTENTS_TO_FILE`, with automatic safe fallback on NTFS, exFAT, and FAT32.
- **Speed Limit & Eco Mode** — Cap transfer bandwidth (`0 = Unlimited`, `10–500 MB/s`) or toggle **Eco Mode** (`25 MB/s` cap) to keep gaming, video editing, and browsing smooth. When Eco Mode is active, the Speed Limit selector automatically disables and restores your previous custom limit when turned off.

### 🛡️ Cryptographic Integrity & Verification
- **Three Hash Algorithms**
  - **BLAKE3** *(default across all systems)* — Fastest cryptographic hash with multi-threaded Merkle tree hashing (`UpdateWithJoin` on chunks ≥ 512 KB).
  - **xxHash3** — Ultra-fast non-cryptographic checksum for minimal CPU overhead (shows a clear guidance dialog when manually selected so users understand the speed vs. security trade-off).
  - **SHA-256** — Included for compatibility with external `.sha256` tools, ISOs, and compliance workflows.
- **Three Verification Modes**
  - **Off** — Maximum raw throughput with no hashing.
  - **On the Fly** *(default)* — Hashes data as it moves through the pipeline with zero extra disk read.
  - **Read-Back** — Re-reads every written file unbuffered (`FILE_FLAG_NO_BUFFERING`) straight from the destination drive, bypassing RAM cache for the strongest end-to-end check (shows a clear guidance dialog explaining the speed trade-off when selected).
- **Self-Healing on Failure** — Immediately deletes any destination copy that fails hash verification and never deletes the source during a Move.
- **Standalone Verify & Checksums Tab**
  - **Hash File** — Compute a file's `BLAKE3`, `xxHash3`, or `SHA-256` fingerprint on demand.
  - **Create Manifest** — Generate standard `.blake3`, `.xxh3`, or `.sha256` sidecar manifests for entire folders.
  - **Verify Manifest** — Audit existing folders for `Valid`, `Corrupted`, or `Missing` files, with UTF-8/UTF-16 BOM support and safe rejection of binary/null-byte files.
  - **Drag-and-Drop Auto-Verify** — Drop any `.blake3`, `.xxh3`, or `.sha256` manifest directly onto the Aura window to validate it immediately.

### 🧠 Atlas Smart Skip, Rules & Duplicate Finder
- **NTFS File-ID-Safe Atlas Index** — Stored in SQLite WAL (`aura_v4.db`), keyed by `(VolumeSerial, 128-bit NTFS File ID)`. Explicitly excludes the source file's own identity so self-matching bugs are structurally impossible.
- **Strict, Predictable Rule Priority**
  1. **Atlas Smart Skip** *(if enabled)* — Skips files whose exact content hash already exists elsewhere inside the destination folder (even under a different filename).
  2. **Matching Size & Timestamp Skip** *(if enabled)* — Instantly skips files at the same destination path with identical size and modified timestamp (within 2 seconds).
  3. **Conflict Policy** — Applies your chosen rule: `Ask Every Time`, `Overwrite`, `Skip`, `Auto Rename`, `Overwrite if Newer`, or `Cancel Transfer` (with **Apply to all**).
- **Built-in Duplicate Finder** — Accessible right from the **Atlas Index** tab. Scans any folder by size then content hash to group identical files regardless of name, suggests which original to keep, and safely moves unwanted duplicates to the **Windows Recycle Bin**.
- **Safe Wipe Warnings** — Both **Clear Index** (Atlas) and **Clear** (History) prompt for confirmation before deleting stored records, while never touching your actual files on disk.

### 🔒 Reliability, Recovery & Data Safety
- **Pre-Flight Disk Space Check** — Validates destination free space *before* copying a single byte and reports exact shortages up front.
- **True Mid-File Resume** — Writes active transfers to `.aura.part` staging files with **16 MB SQLite WAL checkpoints**. Interrupted or cancelled large transfers resume from the last sector-aligned offset and re-hash the written prefix to preserve exact integrity.
- **Auto-Retry (`0–5` attempts)** — Automatically retries transient USB disconnects, network hiccups, and file lock/sharing errors with cancelable backoff.
- **Accurate Pause & Resume** — Freezes elapsed time, speed, throughput chart, and ETA cleanly while paused, with live per-row status updates (`Transferring`, `Paused`, `Verifying`, `Verified`, `Atlas Skip`, `Failed`).
- **Atomic Safe Move** — Original source files are only deleted after destination write, flush, metadata restoration, and verification succeed (and overwriting the exact same file stages safely via `.aura.part` so data is never truncated).
- **Exclude Filters** — Skip unwanted files and folders automatically with editable wildcard rules (defaults to `*.tmp;Thumbs.db;desktop.ini;*.aura.part;node_modules;.git`).
- **Windows Edge-Case Hardening** — Extended long-path support (`\\?\` and `\\?\UNC\`), timestamp and attribute preservation, read-only overwrite handling, and symlink/junction loop protection.
- **Automatic Temp-File Cleanup on Exit** — Removes ephemeral temp files, orphaned `.aura.part` files, and logs older than 14 days on shutdown while preserving `aura_v4.db` (WAL-checkpointed cleanly) and active resumable checkpoints needed across restarts.

### 🖥️ Windows Integration & Power-User Workflow
- **Per-User Explorer Right-Click Menu** *(no admin required)* — Registers **`Copy with Aura 4`**, **`Move with Aura 4`**, and **`Paste with Aura 4`** on files, folders, folder backgrounds, and the Desktop using Aura's native icon. Automatically detects **Copy (`Ctrl+C`)** vs **Cut (`Ctrl+X`)** via `Preferred DropEffect` and normalizes root drives (`I:\`).
- **Single-Instance Named-Pipe IPC** — Routes all Explorer context menu invocations and CLI calls (`--copy`, `--move`, `--paste`, `--dest`) straight into your open Aura window.
- **In-App `Ctrl+V` Paste & Drag-and-Drop** — Paste copied/cut Explorer files anywhere inside Aura or drag files/folders straight onto the window.
- **Live Drives Strip** — Clickable drive cards displaying media type (`SSD`, `HDD`, `USB`, `NET`), usage bar, and free space for one-click destination selection.
- **Multi-Job Queue** — Queue multiple independent jobs back-to-back while a transfer is running, reorder (`↑` / `↓`) or remove (`✕`) waiting jobs, and auto-chain cleanly.
- **Saved Sync Profiles** — Save recurring source/destination/mode/filter setups as reusable one-click presets in SQLite.
- **Post-Transfer Actions** — `Do Nothing`, `Play Sound`, `Open Destination`, **`Safe Eject USB`** (`FSCTL_LOCK_VOLUME` / `FSCTL_DISMOUNT_VOLUME` / `IOCTL_STORAGE_EJECT_MEDIA`), `Put PC to Sleep`, or `Shut Down PC` (with a 30-second cancelable delay via `shutdown /a`).
- **System Tray & Completion Notifications** — Native tray icon (`Open Aura 4`, `Pause / Resume`, `Exit`), optional **Minimize to tray on close**, and completion balloon notifications.

### 🎨 Modern Design, History & Diagnostics
- **Airy Rounded-Rectangle UI** — Built with **WPF-UI** featuring pure-white Light mode and balanced Dark mode, electric violet (`#6E2BF5`) primary actions, soft pastel Overview tiles, floating borderless table rows, and one unified rounded scrollbar across every view.
- **Custom Borderless Dialogs** — Purpose-built rounded modals for alerts/confirmations (`AuraDialog`), side-by-side file conflicts (`ConflictDialog`), engine diagnostics (`SelfTestDialog`), and update checks (`UpdateDialog`).
- **Live Telemetry** — Real-time smoothed speed, ETA, elapsed timer, active worker lane states, and a smooth Bezier throughput sparkline.
- **History & Reports** — Full audit log in SQLite WAL with date column, **Export CSV**, **Export JSON** (with one-click Explorer reveal), **Clear**, and a contextual **Resume Job** button shown only for `Cancelled`, `Paused`, `Failed`, or `Done with Errors` jobs.
- **GitHub Releases Update Checker** — Compares your installed version against GitHub Releases, displays release dates and release notes, and accurately distinguishes **`Update Available`**, **`Ahead of Public Release`**, **`Up to Date`**, and **`Check Failed`**.
- **Built-In Diagnostics & Reset** — Rolling daily logs in `%LocalAppData%\Aura File Transfer Manager\Logs`, one-click **`Reset Defaults`** in Settings, and a **13-test automated regression suite** runnable from **Settings → Run Self-Tests** or CLI (`--self-test`).

---

## Minimum System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit, build 19041 or later) | Windows 11 (64-bit) |
| **Architecture** | x64 (64-bit) | x64 with AVX2 SIMD support |
| **CPU** | Dual-core 2.0 GHz processor | Quad-core or higher (for parallel Direct I/O & BLAKE3) |
| **RAM** | 4 GB | 8 GB or more (for 8–32 MB overlapped buffers) |
| **Disk Space** | 150 MB free for app & SQLite index | 500 MB+ (plus space for transfer staging/destination) |
| **Runtime** | .NET 10 Desktop Runtime *(not required for self-contained builds)* | Self-contained release build |
| **Display** | 1024 × 720 (Per-Monitor DPI v2 aware) | 1280 × 800 or higher |
| **Permissions** | Standard user account *(no administrator rights needed)* | Standard user account |

> **Note:** On **Windows 11**, per-user (`HKCU`) Explorer context menu entries appear under **Show more options** (`Shift + Right-Click`). Direct I/O is supported on local NTFS/ReFS/exFAT/FAT32 drives and automatically falls back to Turbo buffered I/O on network shares or incompatible drivers.

---

## Building from Source

```powershell
# Restore & build (Debug)
dotnet build "Aura File Transfer Manager 4\Aura File Transfer Manager 4.csproj"

# Run the built-in 13-test regression suite
".\Aura File Transfer Manager 4\bin\Debug\net10.0-windows\Aura File Transfer Manager 4.exe" --self-test

# Publish a self-contained single-file Release build (win-x64)
.\build-release.ps1
```

An **Inno Setup** script is included at `installer/Aura4.iss` to package the Release executable with Start Menu shortcuts, optional desktop icon, and automatic Explorer menu registration/cleanup.

---

## CLI & IPC Arguments

| Argument | Description |
| :--- | :--- |
| `--copy <paths...>` | Queue files or folders in **Copy** mode |
| `--move <paths...>` | Queue files or folders in **Move** mode |
| `--paste <folder>` | Paste copied/cut Explorer clipboard files directly into `<folder>` |
| `--dest <folder>` | Pre-select the destination directory |
| `--self-test` | Run the 13 built-in engine regression tests headless |

---

## Tech Stack

| Layer | Library / Technology |
| :--- | :--- |
| **Framework** | .NET 10 (`net10.0-windows`), WPF, C# |
| **UI System** | [WPF-UI](https://github.com/lepoco/wpfui) `4.3.0` + Custom Rounded Design System |
| **MVVM** | [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) `8.4.2` |
| **BLAKE3 Hashing** | [Blake3](https://github.com/xoofx/Blake3.NET) `3.1.0` *(managed SIMD + multi-threaded)* |
| **xxHash3 Hashing** | [System.IO.Hashing](https://www.nuget.org/packages/System.IO.Hashing) `11.0.1` |
| **SHA-256 Hashing** | .NET `IncrementalHash` |
| **Database** | [Microsoft.Data.Sqlite](https://www.nuget.org/packages/Microsoft.Data.Sqlite) `11.0.1` *(WAL mode)* |
| **Native I/O** | Win32 `[LibraryImport]` (`CreateFileW`, `ReadFile`, `WriteFile`, `DeviceIoControl`, `GetFileInformationByHandleEx`) |

---

## Data Storage & Privacy

- All data is stored locally in **`%LocalAppData%\Aura File Transfer Manager\`**:
  - `aura_v4.db` — Settings, Atlas File-ID index, transfer history, mid-file checkpoints, and saved profiles.
  - `Logs\` — Rolling daily activity logs (auto-pruned after 14 days).
- Aura collects **no telemetry**. The only network request the app ever makes is when you manually click **Check Updates** in Settings (GitHub Releases API).

---

<div align="center">

**Aura File Transfer Manager 4** — Reclaim control over your file transfers.  
Built by **[Nothing-Just-a-Code](https://github.com/Nothing-Just-a-Code)**

</div>
