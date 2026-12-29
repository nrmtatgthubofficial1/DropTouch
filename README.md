# TrackPad Zones (Windows — Universal Edition)

**Developer: NRMT**

A fast, lightweight, 100% local open-source Windows reverse-engineering of **ZincWolf Trackpad**, engineered to run smoothly on **both modern Windows 11 laptops and older 10–15-year-old laptops**.

## Quick Start

Double-click **`TrackPadZones.exe`** (or run `.\build.ps1` anytime to rebuild from `src\`). No installers, no external packages, no `.winmd` dependencies!

## Key Controls

- **Toggle ON / OFF:** **`Alt + Copilot`** (modern laptops) **OR** customizable universal hotkey (default **`Ctrl + Alt + Z`** — works on older laptops without a Copilot key!).
- **Emergency Unlock:** double-tap **`Esc`** (or **`Ctrl + Alt + Esc`**).
- **System Tray:** switch Profiles, toggle Bottom-Right Mini-Pad, force normal trackpad, or exit anytime.

## Zones & New Features (v5)

- **Slim Default Boundaries:** Left `4%`, Right `4%`, Top `5%`, Bottom `9.1%` (drag lines or use sliders in **Pad & Boundaries**).
- **Left / Right Edge Actions:** Volume, Screen Brightness (`WMI` → `DDC/CI` external monitor fallback), Vertical Scroll, **Horizontal Scroll**, Zoom, **Switch Browser Tabs**, **Undo/Redo**, **Window Opacity**, or Disabled.
- **Top Edge:** Quick tap runs immediately; **hold ~2.2s** to pop up the floating button bar (46 built-in presets including Pin On Top, Task Manager, Clipboard History, Terminal, Voice Typing, Minimize/Maximize/Close, plus custom hotkeys & apps/URLs).
- **Bottom Edge (50/50 split + Global YouTube Music):** Double-tap Left = **Previous Track**, Double-tap Right = **Next Track**, Slide full bar = **Global Seek Track** (live timestamp on Win 10/11 via late-bound SMTC, media-key fallback on older Windows!).
- **Optional 4-Corner Quick Tap Shortcuts** inside **Pad & Boundaries**.
- **Center Area:** Cursor moves **only inside the Center** when Edge Mode is ON (synced checkbox in `Pad & Boundaries` & `General`). Center Shape Gestures start **OFF** by default.
- **Profiles & Per-App Auto-Switch:** `Default`, `Music & Video`, `Study & Coding`, `Presentation` + save your own custom profiles and optionally auto-switch by active app (`vlc`, `Code`, `POWERPNT`, `brave`, etc.)!
- **Themes & Multi-Monitor HUD:** `Cyber Cyan`, `OLED Pure Black`, `Emerald Studio`, `Sunset Amber`, `Minimal Monochrome`, adjustable opacity/scale/position, active-monitor following, optional chime, and **Performance / Low-CPU Mode**.
- **Export / Import JSON** + automatic `config.json.bak` recovery.

## Compatibility & Stability (Old & New Laptops)

- **Pure .NET Framework 4.x binary** — zero hard WinRT `.winmd` links so it loads cleanly even on Windows 7 SP1 / 8 / 8.1 / 10 / 11!
- **Legacy Screen-Edge Fallback** — auto-activates if a 10–15-year-old laptop lacks a Windows Precision Touchpad HID device.
- **0% Idle CPU** — watchdog timer sleeps completely while no finger is touching the pad.
- **Sleep / Wake Recovery + Hot-Plug Detection** (`WM_INPUT_DEVICE_CHANGE` + `PowerModes.Resume`).
- **Crash Safety Net** — unhandled errors unhook mouse/keyboard hooks immediately and log to `%AppData%\TrackPadZones\crash.log`.
- **100% safe & local** — zero network access, zero keylogging, zero admin rights required.
