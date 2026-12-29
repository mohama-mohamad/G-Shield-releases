<p align="center"><img src="images/icon.png" alt="G-Shield icon" width="128"></p>

# G-Shield

**Finds programs that a virus hid and renamed with a leading `g`, and restores the originals — safely, with full undo.**

[![Latest release](https://img.shields.io/github/v/release/mohama-mohamad/G-Shield-releases?label=latest%20release&color=E3B04B)](https://github.com/mohama-mohamad/G-Shield-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows-0E1A30)](#requirements)
[![Developer](https://img.shields.io/badge/developer-Mohamad%20Mohamad-E3B04B)](https://www.mmouhamad.com/)

This repository hosts only the **ready-to-run application** for download. It is not the source
code repository — the project itself is developed privately and does not live here.

---

## The problem it solves

A well-known virus family infects a PC by renaming every program it finds — `name.exe` becomes
`gname.exe`, hidden with the Hidden and System attributes — and dropping a copy of itself under the
original name instead. Running "your program" actually runs the virus, which then launches the real
one so nothing looks wrong. Simply un-hiding files afterward does **not** fix this: the file with the
original name is still the virus, and the real program is the hidden `g`-file.

G-Shield tells the two apart, quarantines the virus, and restores your original files under their
real names — never the other way around.

## Screenshots

New in 1.2.4: a navy and gold look with its own title bar, dialogs and notifications, in dark or light.

| Scan and repair | Quarantine |
|:---:|:---:|
| ![Scan and repair](images/scan-and-repair.png) | ![Quarantine](images/quarantine.png) |

| Protection | About |
|:---:|:---:|
| ![Protection](images/protection.png) | ![About](images/about.png) |

| File attributes | History and undo |
|:---:|:---:|
| ![File attributes](images/file-attributes.png) | ![History and undo](images/history-and-undo.png) |

A connected USB drive is scanned automatically, with its own notification styled like the rest of
the app instead of a plain system popup:

![USB notification](images/usb-notification.png)

Questions and warnings use the same style:

![Confirmation dialog](images/confirm-dialog.png)

## Features

- **Read-only scanning** — nothing is changed until you approve a repair.
- **Evidence-based detection** — a hidden `g`-file is only treated as a virus copy with real
  evidence (a matching signature, a duplicate, an empty decoy, or code repeated across several
  different hidden originals); an ambiguous pair is reported, never auto-repaired. Common GNU/Unix
  tool pairs (`gzip`/`zip`, `gawk`/`awk`, ...) are never flagged on a name or size heuristic alone.
- **Automatic USB protection** — a newly connected drive is scanned the moment it appears. Anything
  G-Shield is already confident about (a matching virus signature, or a safe restore of your own
  hidden/duplicate/empty-decoy file) is repaired immediately and automatically; anything less
  certain is only reported, with a notification asking you to review it.
- **Scheduled daily scan** — every drive is scanned once a day in the background, on by default.
- **Quarantine, not deletion** — removed files are scrambled and kept, never deleted outright. The
  Quarantine tab can also open the repaired original's folder directly, not only restore the virus.
- **One-click undo** — every repair session can be fully reversed from the History tab.
- **Real-time alerts** — a notification appears the moment a hidden `g`-file shows up on a watched drive.
- **Virus signature exchange** — import or export confirmed signatures to share between machines.
- **Microsoft Defender integration** — check any result with Defender directly from the app.
- **File attributes tool** — find and change Hidden / System / Read-only / Archive on any files.
- **Self-install / uninstall** — adds G-Shield to the Start Menu and Windows' Apps list with one
  click, no admin rights needed; portable mode is still available if you'd rather not install it.
- **Headless protection** — `gshield-cli watch` gives the same real-time repair-or-report behavior
  with no GUI, for a server or a scheduled task.
- **Event Log audit trail** — every automatic repair and every finding left for review is recorded
  in the Windows Event Log, so there's a record even with the app closed.
- **Signed automatic updates** — the app checks for new releases in the background and installs
  them silently; only a release signed with the developer's private key is ever accepted.
- **Consistent design** — a navy and gold theme (dark by default, light optional) across the window,
  title bar, dialogs, notifications and tray menu.
- **Keeps protecting when closed** — closing the window leaves G-Shield next to the clock; use Exit on
  its icon to quit, or turn this off in Protection.
- **Quick input** — press Enter to scan or search, or drop a folder onto the results table.

## Download

Get the latest version from the **[Releases page](https://github.com/mohama-mohamad/G-Shield-releases/releases/latest)**:

- `GShield.exe` — the desktop application. Run it directly (portable), or use Settings → Install to
  add it to the Start Menu and Windows' Apps list.
- `gshield-cli.exe` — the same engine from the command line, for scripting, `watch`-mode protection,
  and WinPE boot media.

No installer is required — download and run. The app keeps itself updated afterward.

## Requirements

Windows 10 or later, with .NET Framework 4.x (included in Windows by default).

## Good to know

- G-Shield is **not an antivirus**. Keep Microsoft Defender (or your usual antivirus) enabled —
  G-Shield specifically targets this one virus family and its renaming behavior.
- The application is not code-signed with a commercial certificate, so Windows SmartScreen may warn
  on first run. Updates, once installed, are verified against a private signing key before they are
  ever applied.
- Real-time alerts work only while G-Shield is running; it has no background service.

## Developer

[Mohamad Mohamad](https://www.mmouhamad.com/)
