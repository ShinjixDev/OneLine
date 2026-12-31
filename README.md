<img src="OneLine.png" width="96" alt="OneLine logo">

# OneLine

**English** · [Italiano](README.it.md)

Free all-in-one PC toolkit for Windows: GPU tuning, network monitoring, cleanup, a PC change diary, an in-game overlay, a desktop island, program updates, disk health and file sharing with nearby devices. Turn off the modules you don't need.

**[Download the latest version](https://github.com/ShinjixDev/OneLine/releases/latest)** · 64-bit Windows 10 (1809 or later) or Windows 11 · English and Italian

![OneLine's Home page with temperatures, memory, free space, ping and a card for each module](images/en/home.png)

| VoltLine: GPU tuning | NetLine: network |
|:---:|:---:|
| <img src="images/en/voltline.png" width="410" alt="VoltLine with profiles, voltage curve and fan curve"> | <img src="images/en/netline.png" width="410" alt="NetLine with the ping chart and connection details"> |
| **CleanLine: cleanup** | **TimeLine: what changed** |
| <img src="images/en/cleanline.png" width="410" alt="CleanLine with the space found in each category"> | <img src="images/en/timeline.png" width="410" alt="TimeLine pointing to a driver as the cause of an FPS drop"> |
| **OverLine: in-game overlay** | **DynamicLine: desktop island** |
| <img src="images/en/overline.png" width="410" alt="OverLine with the overlay preview and its options"> | <img src="images/en/dynamicline.png" width="410" alt="The island in three forms: small, with an alert, and open with music"> |
| **WinGetLine: program updates** | **DiskLine: disk health** |
| <img src="images/en/wingetline.png" width="410" alt="WinGetLine with the list of programs to update"> | <img src="images/en/diskline.png" width="410" alt="DiskLine with a disk's temperature, life left and data written"> |
| **SendLine: file sharing** | **Send from the island** |
| <img src="images/en/sendline.png" width="410" alt="SendLine with two files to send, favorite devices and recent transfers"> | <img src="images/en/isola-file.png" width="410" alt="The island: drop files here, accept a request, choose who to send to"> |

<sub>Screenshots use sample data. Click one to enlarge it.</sub>

- [What it does](#what-it-does)
- [Install](#install)
- [First steps](#first-steps)
- [Privacy](#privacy)
- [Updates and safety](#updates-and-safety)
- [Known limits](#known-limits)
- [FAQ](#faq)
- [Licence and third-party components](#licence-and-third-party-components)

## What it does

### VoltLine: GPU tuning (NVIDIA only)
- Shows temperature, clocks, voltage, power, memory and fan speed.
- Creates profiles with power limit, max clock, core and memory offsets, FPS limit and fan curve.
- Switches profile when a chosen game starts, then switches back.
- Imports GPU Tweak III profiles.

### NetLine: network
- Tracks ping, jitter, packet loss and traffic per program.
- Shows the ping to your game's server, marked when it is an estimate.
- Includes a speed test for lines up to 5 Gb/s and a DNS switcher (Cloudflare, Google, Quad9).
- **Gaming Mode** temporarily blocks background updates with Windows Firewall rules while you play.

### CleanLine: cleanup and uninstall
- Removes temporary files, update leftovers, crash dumps, and shader and launcher caches, with a file preview.
- Offers Quick, Full and Game profiles, plus optional scheduled cleanup.
- Uninstalls programs, then shows what was left behind. You choose what to remove.
- Manages the programs that start with Windows.

### TimeLine: what changed on your PC
- Keeps a local diary of installed, updated and removed programs, drivers, Windows updates, startup changes, crashes and blue screens.
- Records FPS, GPU temperature and stutters for each full-screen game session of at least 5 minutes.
- When you close the game, shows a short recap on the island: play time, FPS, temperature and stutters.
- Tells you when a game's FPS drop and points to a change that may explain it. Stutters are only counted.

### OverLine: in-game overlay
- Shows FPS, frametime, ping, CPU, RAM, VRAM, and GPU load, temperature, clock and power.
- Reads NVIDIA and AMD cards, and optionally the processor temperature.
- Appears automatically in full-screen games, or with **Alt+Shift+O**.
- Doesn't modify the game's files or memory.

### DynamicLine: desktop island
- Shows music controls, volume, a per-app mixer, a timer, battery status and alerts from the other modules.
- Lets you drop files on it to send them with SendLine, and accept or decline the ones you receive.
- Hides when a game or video is in full screen.

### WinGetLine: program updates
- Finds and installs updates through winget, Windows' package manager.
- Lets you update one program or all of them, skip a version, or ignore a program.
- Optional automatic updates (off by default) run one at a time, never while you play or while the program's window is open.

### DiskLine: disk health
- Shows temperature, life left, data written, power-on hours and errors for SSDs and hard drives.
- Warns you only when there is a real problem, such as overheating, a worn-out SSD or new errors.
- Only reads from the disks: it never writes to them, runs tests or changes their settings.

### SendLine: file sharing
- Sends and receives files, folders and text with Android phones that have [SendLine Mobile](https://github.com/ShinjixDev/SendLine-Mobile), our free app, and with phones and computers that have [LocalSend](https://localsend.org), a free app by other authors. You don't need LocalSend on this PC.
- Marks your favorite devices with a star and checks their identity, not just their name.
- **Favorites only** ignores every other device on the network and stays hidden from them.
- Shows a QR code to get SendLine Mobile and another to pair your phone.
- If SendLine Mobile is closed, the transfer waits and starts when you open it.
- Works on your local network, without accounts or cloud.
- To send, drag files onto the island or into SendLine's page and choose a device.
- Nothing is saved until you accept, and existing files are never overwritten.

### The rest
- User manual included, in English and Italian. The **?** in each module opens it at the right chapter.
- Light, dark and OLED themes.
- Put the modules in the order you like, in the sidebar and on Home.
- Backup of settings and profiles in a single file, by hand or automatically once a week in a folder you choose.
- Modules you turn off use no resources.

## Install

1. Open the [latest release](https://github.com/ShinjixDev/OneLine/releases/latest) and download `OneLine-Setup-<version>.exe`.
2. Run it. The installer isn't digitally signed for Windows, so SmartScreen may show a warning: choose **More info**, then **Run anyway**.
3. On first start, choose which modules to use. You can change them later in General settings.

`OneLine-update.json` is used by the automatic updates: you don't need to download it. The SHA-256 of each download is in the notes of its release.

### Portable version

Prefer a USB drive, or don't want to install anything? Download `OneLine-Portable-<version>.zip` from the same page, extract the whole zip and open `OneLine.exe`.

- Your data stays in the `Dati` folder next to the program, separate for each PC: an overclock made on one PC is never applied to another.
- The X closes it completely. If a module is still working, it asks first.
- It doesn't start with Windows, has no scheduled cleanup and doesn't install PawnIO.
- It tells you about new versions, but you update it by hand: replace the files and keep the `Dati` folder.
- Close the installed OneLine first, if you have it on the same PC. Keep the portable one in a folder only you can change, because it runs as administrator.

OneLine always runs as administrator, because it needs those rights to tune the card, read FPS and change the DNS. To remove it, use **Settings > Apps** in Windows.

## First steps

| To | Do this |
|---|---|
| Open the manual | General settings > Manual, or **?** at the top of each module |
| Turn modules on or off | General settings > Modules |
| Change the order of the modules | General settings > Modules > Reorder |
| Back up your settings every week | General settings > Backup > Choose a folder |
| Start OneLine with Windows | General settings > Startup |
| Create a GPU profile | VoltLine > New profile, then Apply |
| Switch profile with a game | VoltLine > ⚙ > Games |
| See your game's ping | NetLine > Game, with the game open |
| Free up space | CleanLine > Analyze, check the list, then Clean |
| Uninstall a program and its leftovers | CleanLine > Programs |
| Show or hide the overlay | Alt+Shift+O |
| See the processor temperature | General settings > Sensors > Processor temperature |
| Pair an Android phone | SendLine > Pair phone, then scan the code with SendLine Mobile |
| Send files to a phone | Drag the files onto the island and choose the phone, then open SendLine Mobile. With LocalSend, open it first |
| Receive files | Keep SendLine on, send from the other device, then Accept |
| Update every program | WinGetLine > Update all |

## Privacy

- No data is sent to the author. There are no accounts and no ads.
- TimeLine's diary, game sessions and settings stay on your PC.
- **NetLine** contacts Cloudflare and Google for ping, Cloudflare for the speed test, ipinfo.io for the location of the game's server and, when comparing DNS servers, Quad9.
- **WinGetLine** uses winget's online sources.
- **SendLine** transfers go directly between your devices, encrypted, without going through the Internet. While it is on, devices on your network can see your PC's name; you can change it, or turn on "Favorites only" to stay hidden.
- **OneLine** checks GitHub for updates once a day; you can turn this off.
- **PawnIO** is downloaded from GitHub only if you turn on the processor temperature.

## Updates and safety

OneLine looks for a new version once a day, never during a game, and installs nothing until you click. Before installing, it checks that the update is signed by the author and that the file matches. The portable version only opens the download page.

- **GPU:** new profiles go on a 10-minute trial. After a crash the card returns to factory settings, and above 85 °C the fans run at 100%. If the graphics driver resets, your tested profile is applied again; after a second reset within 30 minutes, the card goes back to factory settings.
- **Cleanup:** it only works in the listed folders and skips files in use. Cleaned files are deleted permanently.
- **Uninstall leftovers:** files go to the Recycle Bin and registry keys are backed up first.
- **Received files:** they are saved in the folder you choose, marked as downloaded from the Internet, and never opened automatically.
- **Firewall:** Gaming Mode's rules are removed when you stop playing or close OneLine. SendLine's rule is removed when you turn it off or close OneLine.

## Known limits

- **VoltLine:** full support on desktop RTX and GTX 16 cards, partial on older cards and laptops. Don't use it with MSI Afterburner or GPU Tweak. Unstable settings can crash games or the PC.
- **AMD cards:** monitoring only, and new. So far it has been checked on an RX 6900 XT; other models may not report everything.
- **FPS:** DirectX 9–12 only, not Vulkan or OpenGL.
- **Processor temperature:** tested on an Intel Core i5-14400F. AMD Ryzen support hasn't been tested yet.
- **Disk health:** some disks and USB adapters don't provide all the data. A disk can fail without warning, so keep backups.
- **SendLine:** both devices must be on the same network, and guest networks often block it. Close LocalSend on this PC while you use it. Devices that ask for a PIN aren't supported. SendLine Mobile is Android only and receives while it is open; waiting transfers are lost if you close OneLine.
- **Speed test:** it uses real data, about 400 MB at 300 Mb/s, 2 GB at 1 Gb/s and 5 GB at 5 Gb/s.

## FAQ

**Why does Windows show a warning when I open the installer?**
The installer doesn't have a paid digital certificate, so SmartScreen doesn't recognise it. You can compare its SHA-256 with the one in the release notes.

**Is the overlay safe with anti-cheat?**
OverLine doesn't touch the game's files or memory: it reads FPS from Windows. No program can speak for every anti-cheat, though.

**What is PawnIO?**
A free [driver](https://pawnio.eu) by another author that gives access to the processor's sensors. Windows doesn't provide that temperature to programs. It is off by default and OneLine only uses it to read. Turning the switch off, or uninstalling OneLine, removes it, unless it was already on the PC. If you play on FACEIT, don't turn it on: its anti-cheat may block it.

**Something doesn't work. What should I do?**
[Report it](https://github.com/ShinjixDev/OneLine/issues) with your OneLine and Windows versions and your graphics card. In General settings, **Open the data folder** takes you to `errori.log`, if there is one: it helps find the cause. Read it before sharing it, because it can contain folder names from your PC.

**Where is the source code?**
OneLine isn't open source: only the installer and the portable version are published here.

## Licence and third-party components

OneLine is free to use and share unmodified. Selling it, modifying it or publishing it under another name is not allowed. Read the [full licence](LICENSE.txt).

It includes [.NET](https://github.com/dotnet/runtime) and [TraceEvent](https://github.com/microsoft/perfview) (MIT), and two [PawnIO modules](https://github.com/namazso/PawnIO.Modules) ([LGPL 2.1 or later](Licenza%20LGPL-2.1.txt)). Details are in the [list of components](Componenti%20di%20terze%20parti.txt).

OneLine is an independent project, not affiliated with NVIDIA, AMD, Intel, Microsoft, LocalSend or the other companies mentioned. Trademarks belong to their owners.

Copyright © 2026 Alessandro Cavallari
