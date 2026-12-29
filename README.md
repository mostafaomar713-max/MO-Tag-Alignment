# MO-Tag Alignment

Standalone installer and distribution page for the **MO-Tag Alignment** add-in for **Autodesk Revit (2020–2026)**.

> This repository distributes the ready-to-install Windows setup executable only (no source code).

## Direct Download

- **[Download MO-Tag-Alignment-Setup.exe (Latest Release)](https://github.com/mostafaomar713-max/MO-Tag-Alignment/releases/latest/download/MO-Tag-Alignment-Setup.exe)**
- [View all releases & changelogs](https://github.com/mostafaomar713-max/MO-Tag-Alignment/releases)

## Compatibility

| Item | Requirement / Support |
| --- | --- |
| Autodesk Revit | **2020, 2021, 2022, 2023, 2024, 2025, 2026** |
| Operating System | Windows 10 / Windows 11 (64-bit) |
| Runtime | `.NET Framework 4.8` (built into Windows 10 & 11 — no extra runtime required) |
| Permissions | Per-user install into `%APPDATA%\Autodesk\Revit\Addins` (**no admin rights required**) |

## Features (`MO-Tag Alignment` Ribbon Tab)

### 1. Tag Alignment
- **Align Tags** — Configure angle, horizontal landing length, spacing, and justification with a live diagram preview, then pick a placement point.
- **Annotation Dashboard** — Modeless dashboard that stays open while you work, with live updates and **Auto-Align New Tags**.
- **Quick Align** — Instantly align selected tags using your last saved settings.
- **Exact Leader Geometry** — Supports **0°, 30°, 45°, 60°, and 90°** angled leader legs with guaranteed straight horizontal landings.
- **Visible-Text Justification** — Aligns **Left / Right / Center** directly to the actual visible text edge (ignoring family reference-plane offsets or invisible label borders).
- **Zero-Crossing Layout** — Orders tags cleanly to avoid leader crossings across Duct, Pipe, Equipment, Spatial, and Text Note annotations.

### 2. Alignment Offset
- **Align Left / Align Right** — Flush alignment on the exact visible text or element edge (single Text Note justifies in place).
- **Center / Top / Middle / Bottom** — Fast alignment across selected Text Notes, Tags, and Revit elements.
- **Distribute V / Distribute H** — Evenly space 3 or more selected elements vertically or horizontally.
- **Offset Align** — Align selected items to a picked reference point with a configurable offset distance.

## Installation & Uninstall

1. Download **`MO-Tag-Alignment-Setup.exe`** from the link above.
2. Double-click the file to launch the installer (single file, no extra dependencies).
3. The installer automatically detects all installed Revit versions (2020–2026) and checks them for you.
4. Click **`Install / Update`** to install or update. Restart Revit if it was open during installation.
5. To remove the add-in at any time, open the same `.exe`, select the Revit versions, and click **`Uninstall`**.

> **Windows SmartScreen note:** Because the installer is not digitally code-signed, Windows may display *"Windows protected your PC"* on first launch. Click **More info → Run anyway** to proceed.
