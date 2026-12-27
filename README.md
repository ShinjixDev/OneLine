<img src="OneLine.png" width="96" alt="OneLine logo">

# OneLine

**All-in-one PC toolkit for Windows, free:** GPU tuning, network monitoring, cleanup, a PC change diary, an in-game overlay, a desktop island, program updates and disk health. Turn off the modules you don't need.

## Download
Get the installer from the [latest release](https://github.com/ShinjixDev/OneLine/releases/latest). It is available in English and Italian. After that, OneLine tells you when a new version is out and installs it with one click.

## Modules

### VoltLine: GPU tuning (NVIDIA only)
- Shows temperature, clocks, voltage, power, memory and fan speed.
- Creates profiles with power limit, max clock, core and memory offsets, FPS limit and fan curve.
- Switches profile when a chosen game starts, then switches back.
- Imports GPU Tweak III profiles.
- Puts new profiles on a 10-minute trial, returns to factory settings after a crash, and runs the fans at 100% above 85 °C.
- Reconnects to the card after a graphics driver reset and applies your tested profile again. After a second reset within 30 minutes, it goes back to factory settings.

### NetLine: network
- Tracks ping, jitter, packet loss and traffic per program.
- Shows the ping to your game's server, marked when it is an estimate.
- Includes a speed test for lines up to 5 Gb/s and a DNS switcher (Cloudflare, Google, Quad9).
- **Gaming Mode** temporarily blocks background updates with Windows Firewall rules while you play.

### CleanLine: cleanup and uninstall
- Removes temporary files, update leftovers, crash dumps, and shader and launcher caches, with a file preview.
- Offers Quick, Full and Game profiles, plus optional scheduled cleanup.
- Uninstalls programs, then shows what was left behind. You choose what to remove: files go to the Recycle Bin and registry keys are backed up first.
- Manages the programs that start with Windows.

### TimeLine: what changed on your PC
- Keeps a local diary of installed, updated and removed programs, drivers, Windows updates, startup changes, crashes and blue screens.
- Records FPS, GPU temperature and stutters for each full-screen game session.
- Tells you when a game's FPS drop and points to a change that may explain it. Stutters are only counted.

### OverLine: in-game overlay
- Shows FPS, frametime, ping, CPU, RAM, VRAM, and GPU load, temperature, clock and power.
- Reads NVIDIA and AMD cards, and optionally the processor temperature.
- Appears automatically in full-screen games, or with **Alt+Shift+O**.
- Doesn't modify the game's files or memory.

### DynamicLine: desktop island
- Shows music controls, volume, a per-app mixer, a timer, battery status and alerts from the other modules.
- Hides when a game or video is in full screen.

### WinGetLine: program updates
- Finds and installs updates through winget, Windows' package manager.
- Lets you update one program or all of them, skip a version, or ignore a program.
- Optional automatic updates (off by default) run one at a time, never while you play or while the program's window is open. Programs it can't check are updated by hand only.

### DiskLine: disk health
- Shows temperature, life left, data written, power-on hours and errors for SSDs and hard drives.
- Warns you only when there is a real problem, such as overheating, a worn-out SSD or new errors. It never checks while you play.
- Only reads from the disks: it never writes to them, runs tests or changes their settings.

## Good to know
- **SmartScreen:** the installer isn't digitally signed, so Windows may show a warning.
- **Speed test data:** about 400 MB at 300 Mb/s, 2 GB at 1 Gb/s, 5 GB at 5 Gb/s.
- **Requirements:** 64-bit Windows 10 (1809 or later) or Windows 11. OneLine always runs as administrator.
- **VoltLine:** full support on desktop RTX and GTX 16 cards, partial on older cards and laptops. Don't use it with MSI Afterburner or GPU Tweak. Unstable settings can crash games or the PC.
- **AMD cards:** monitoring only, and new. So far it has been checked on an RX 6900 XT; other models may not report everything.
- **Processor temperature:** optional and off by default. Turning it on in Settings downloads and installs [PawnIO](https://pawnio.eu), a driver by another author; OneLine only uses it to read. Turning it off, or uninstalling OneLine, removes it unless it was already on the PC. FACEIT's anti-cheat may block it. Tested on an Intel Core i5-14400F; AMD Ryzen support hasn't been tested yet.
- **FPS:** DirectX 9–12 only, not Vulkan or OpenGL.
- **Disk health:** some disks and USB adapters don't provide all the data. A disk can fail without warning, so keep backups.
- **Cleanup:** cleaned files are deleted permanently.
- **Privacy:** no data is sent to the author. NetLine contacts Cloudflare, Google, ipinfo.io and, when comparing DNS servers, Quad9; WinGetLine uses winget's online sources. OneLine checks GitHub for updates once a day; you can turn this off. PawnIO is downloaded from GitHub only if you turn on the processor temperature.
- **Languages and themes:** English and Italian; light, dark and OLED.

## Licence
OneLine is free to use and share unmodified, but it is not open source. Selling it, modifying it or publishing it under another name is not allowed. Read the [full licence](LICENSE.txt) and the list of [third-party components](Componenti%20di%20terze%20parti.txt).

Copyright © 2026 Alessandro Cavallari
