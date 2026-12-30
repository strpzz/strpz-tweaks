<div align="center">

<a href="https://github.com/strpzz/strpz-tweaks/releases/latest"><img src=".github/assets/banner.webp" alt="STRPZ TWEAKS" width="100%"></a>

<h1>STRPZ TWEAKS</h1>

**Tune Windows for gaming. See every change. Undo it with one click.**

[![Latest release](https://img.shields.io/github/v/release/strpzz/strpz-tweaks?style=for-the-badge&label=release&color=9500FF&labelColor=140A1E)](https://github.com/strpzz/strpz-tweaks/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/strpzz/strpz-tweaks/STRPZ-TWEAKS-Setup.exe?displayAssetName=false&style=for-the-badge&label=downloads&color=B400E6&labelColor=140A1E)](https://github.com/strpzz/strpz-tweaks/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-D100D1?style=for-the-badge&labelColor=140A1E)
![English and German](https://img.shields.io/badge/language-EN%20%7C%20DE-E600C3?style=for-the-badge&labelColor=140A1E)
[![Discord](https://img.shields.io/badge/Discord-join-F500C8?style=for-the-badge&logo=discord&logoColor=white&labelColor=140A1E)](https://discord.com/invite/strpz)

<br>

<a href="https://github.com/strpzz/strpz-tweaks/releases/latest/download/STRPZ-TWEAKS-Setup.exe"><img src=".github/assets/download.svg" alt="Download for Windows" height="56"></a>

<sub>Everything it needs is included, about 60 MB</sub>

[Screenshots](#screenshots) · [Features](#features) · [Install](#install) · [Security](#security-and-transparency) · [Roadmap](#roadmap)

</div>

<img src=".github/assets/divider.svg" alt="" width="100%">

STRPZ TWEAKS puts useful Windows gaming settings, clean-up tools and an app installer into one fast, dark desktop app. Each switch says what you gain and what it costs, and nothing changes until you press **Apply**.

## Screenshots

<img src=".github/assets/tweaks.webp" alt="Tweaks page with presets, categories and switches" width="100%">

| App Installer | Utilities | Themes and settings |
| :---: | :---: | :---: |
| <img src=".github/assets/installer.webp" alt="App Installer page"> | <img src=".github/assets/utilities.webp" alt="Utilities page"> | <img src=".github/assets/settings.webp" alt="Settings page with twelve themes"> |

## Why STRPZ TWEAKS?

- **It shows your real settings.** The switches reflect what Windows is doing right now, also when you changed something elsewhere.
- **It remembers how things were.** Before the first change, the original value is saved. *Undo everything* puts exactly that back.
- **It explains the downside too.** Every tweak names its trade-off, its risk level and whether it needs a restart.
- **It keeps a log.** While changes are applied, you can read each step.
- **It makes no big promises.** There are no "+200 FPS" claims here. What you gain depends on your PC, and some tweaks are simply about comfort or privacy.

## Features

### 🎛️ Tweaks

Up to 30 switches. The app only lists the ones that fit your PC.

| Category | What you can change |
| --- | --- |
| **Performance** | Background apps, priority of the active window, SysMain, search indexing on battery, hibernation, faster shutdown |
| **Gaming** | Game Mode, GPU scheduling, background recording, full-screen and windowed optimizations, raw mouse movement |
| **Network** | Packet bundling, multimedia throttling, update sharing, adapter power saving |
| **Privacy** | Diagnostic data, advertising ID, activity history, suggested content, location, assistant button |
| **Visuals** | Transparency, window animations, classic right-click menu, file extensions, taskbar widgets |
| **Power** | High performance plan, USB suspend, PCIe power saving |

Start with a preset (**Balanced**, **Competitive**, **Streaming**) or go back with **Windows default**. If a preset would turn off something you use, the app asks first.

### 📦 App Installer

29 popular apps for browsing, gaming, streaming, work and development. Pick several and install them in one go through [WinGet](https://learn.microsoft.com/windows/package-manager/), Microsoft's package manager. Remove them again with the uninstall button. Every app also links to its official website.

### 🎮 Controller

- **Polling rate test:** shows how often your controller reports, how steadily, and your last result to compare with.
- **Stick test:** checks drift, suggests a dead zone and shows whether each stick reaches its full range.
- **Overclocking for PS4 and PS5 controllers:** a video guide inside the app and a link to the software by [Battle Beaver Customs](https://battlebeavercustoms.com/pages/overclocking). It is not part of STRPZ TWEAKS, does not work with Xbox controllers, and its guide turns off Memory Integrity, a Windows security feature. Anti-cheat programs may object to the driver.

### 🧰 Utilities

| Clean up | Repair | Measure |
| --- | --- | --- |
| Temporary files | Check system files | Speed test (opens speedtest.net) |
| Shader cache | Reset network stack | Driver check through Windows Update |
| Old Windows updates | Flush DNS cache | |
| Remove Microsoft Edge | | |

### And also

- **Dashboard** with live processor, graphics, memory and drive load
- **System information** with a report you can copy
- **Startup manager** for the apps that open when you sign in
- **Restore points**, offered before your first change
- **Updates inside the app**, only installed when you say yes
- **Twelve themes** that also color the logo and the loading screen, adjustable glow, English and German

## Install

1. **[Download STRPZ-TWEAKS-Setup.exe](https://github.com/strpzz/strpz-tweaks/releases/latest/download/STRPZ-TWEAKS-Setup.exe)**
2. Open it and follow the steps.
3. Start STRPZ TWEAKS from your desktop or the Start menu.

> [!NOTE]
> The setup is not signed with a paid certificate yet, so Windows may show **"Windows protected your PC"**. Only continue if you downloaded the file from this page. You can [compare its checksum](#check-your-download) first. Then choose *More info* > *Run anyway*.

**Update:** the app looks for new versions when it starts. You can also use *Check for updates* in the sidebar.
**Uninstall:** Windows Settings > Apps. Tweaks you applied stay active, so use *Undo everything* first if you want them gone.

## System requirements

| | |
| --- | --- |
| **Windows** | Windows 10 (version 1809 or newer) or Windows 11, 64-bit |
| **Disk space** | About 200 MB |
| **Other software** | None. The .NET runtime is included |
| **App Installer page** | WinGet, which is part of current Windows versions |
| **Administrator rights** | For the setup, and only for changes that need them |

## Security and transparency

- **The source code is not public.** Instead, this page and the app tell you plainly what it does, and you can check the results yourself in the log and in Windows.
- **No data is collected.** No account, no tracking, no ads. Your settings stay on your PC.
- **When it goes online:** at the start it asks GitHub for the newest version (you can turn that off). The App Installer uses WinGet, the driver check uses Windows Update, the video guide loads from GitHub, and links open in your browser.
- **It runs without administrator rights.** Windows asks for permission only when a change needs it.
- **Updates are signed.** The app refuses any update without a valid STRPZ signature or with the wrong checksum. If installing fails, your old version stays.

### Check your download

Open PowerShell in your download folder and compare the result with the SHA-256 on the [release page](https://github.com/strpzz/strpz-tweaks/releases/latest):

```powershell
Get-FileHash .\STRPZ-TWEAKS-Setup.exe
```

Found a security problem? Please read [SECURITY.md](SECURITY.md).

> [!WARNING]
> Changing Windows settings always carries some risk. Create a restore point and back up important files first. You use the app at your own risk.

## Contribute

The code is not open, but good ideas and clear bug reports help a lot. See [CONTRIBUTING.md](CONTRIBUTING.md).

- 🐛 [Report a bug](https://github.com/strpzz/strpz-tweaks/issues/new?template=bug.yml)
- 💡 [Suggest a tweak or feature](https://github.com/strpzz/strpz-tweaks/issues/new?template=idea.yml)
- 💬 [Talk to us on Discord](https://discord.com/invite/strpz)

## Roadmap

Ideas for later versions, without dates or promises:

- [ ] Signed installer, so the Windows warning disappears
- [ ] Error reports you can read and copy yourself
- [ ] Before and after measurements, so you can see what a tweak does on your PC
- [ ] Follow the Windows language on the first start
- [ ] More languages

## Credits

Built with [.NET and WPF](https://github.com/dotnet/wpf) by Microsoft and contributors. Typefaces: [Archivo](https://github.com/Omnibus-Type/Archivo) and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono). Icons: [Lucide](https://lucide.dev), [Simple Icons](https://simpleicons.org) and [Devicon](https://devicon.dev). Installer made with [NSIS](https://nsis.sourceforge.io). Edge removal script by ave9858 (CC0).

<img src=".github/assets/divider.svg" alt="" width="100%">

<div align="center">
<sub>© 2026 STRPZ. All rights reserved. Not connected to Microsoft or the makers of the listed apps. Names and logos belong to their owners.</sub>
</div>
