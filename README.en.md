# Generic Interoperability Mod Launcher (GIML)

[简体中文](README.md) | **English**

⚡ **Generic Interoperability Mod Launcher** — A Mod compatibility and error-recovery tool

<div align="center">
  <img src="icon.png" alt="GIML Icon" width="200">

  <p>
    <a href="https://github.com/CHN-HelloWorld/GIML/releases/latest"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHN-HelloWorld%2FGIML%2Freleases%2Flatest&amp;query=%24.tag_name&amp;label=version&amp;color=blue&amp;cacheSeconds=300" alt="Latest release"></a>
    <img src="https://img.shields.io/badge/platform-Windows-lightgrey.svg" alt="Platform">
    <img src="https://img.shields.io/badge/license-Proprietary-red.svg" alt="License">
    <a href="https://github.com/CHN-HelloWorld/GIML/releases/latest"><img src="https://img.shields.io/github/downloads/CHN-HelloWorld/GIML/total" alt="Downloads"></a>
  </p>

  **💬 QQ Group: [1075913947](https://qm.qq.com/q/qYrUfeigeI)**
</div>

> **Compatibility notice**: The current version is tested only with supported versions of the target PC game client. Compatibility may change as the target client changes and is not guaranteed on every device or version.

---

## 📷 Screenshots

<div align="center">

<details open>
<summary><b>📱 Main Window</b></summary>
<br>
<img src="RunImage1.png" alt="GIML 4.0.0 main window" width="80%">
</details>

<details>
<summary><b>⚙️ Settings</b></summary>
<br>
<img src="RunImage2.png" alt="Launch and paths" width="80%">
<br><br>
<img src="RunImage3.png" alt="FPS and display" width="80%">
</details>

<details>
<summary><b>🎨 Personalization</b></summary>
<br>
<img src="RunImage4.png" alt="Themes and backgrounds" width="80%">
</details>

<details>
<summary><b>🔌 Extensions</b></summary>
<br>
<img src="RunImage5.png" alt="Custom plugin management" width="80%">
</details>

<details>
<summary><b>📊 Playtime Statistics</b></summary>
<br>
<img src="RunImage6.png" alt="Playtime statistics" width="80%">
</details>

</div>

> Screenshots are for interface illustration only; plugin paths and statistics are examples.

---

## 📥 Quick Start

### System Requirements

| Item | Requirement |
|---|---|
| OS | Windows 10 / 11 |
| Privileges | Administrator (required to create symbolic links) |
| File system | The drive it runs from must be NTFS |
| Display | High-DPI adaptive, multi-monitor compatible |

### Installation

1. Download the latest release from the [Releases](https://github.com/CHN-HelloWorld/GIML/releases) page
2. Extract it to any folder (on an NTFS drive)
3. **Right-click the program → Run as administrator**

### First-Time Setup
> New XXMI users must launch the game through XXMI once first so that GIMI can initialize, before they can continue using GIML.

1. **Select the loader folder in the setup wizard** — GIMI / 3DMigoto is detected automatically; no manual mode switch is needed

2. **Configure the folder path**

   | Mode | Target path to select | Required contents | Optional contents |
   |---|---|---|---|
   | GIMI | The GIMI directory of XXMI | Core, Mods, ShaderFixes folders, and d3dx.ini | d3dcompiler_47.dll, d3dx_user.ini |
   | 3DMigoto | The 3DMigoto program directory (compatible with d3dxSkinManage's work directory) | Mods, ShaderFixes folders, 3DMigoto Loader.exe, d3dx.ini | d3dcompiler_46.dll, d3dx_user.ini |

   `ShaderCache` is created automatically when needed. If "Use GIMI's DLL" is selected, keep the original loader's `d3d11.dll` as well.

3. **Set the game path and finish setup** — select the game executable, then read and accept the usage terms

4. **Advanced settings (optional)** — open ⚙️ Settings in the sidebar for Launch & paths, Compatibility & recovery, and FPS & Display; manage plugins under 🔌 Extensions

Settings are saved automatically. If saving fails, follow the message to correct the issue and retry.

### Daily Use

> **Run as administrator** → **Click Launch** → **Wait for launch completion**

The main window normally closes about 3 seconds after a successful launch; some themes play a completion animation first. Playtime tracking continues after the launcher closes.

> ⚠️ **Fair-play commitment**: If frame-rate adjustment is enabled, the program automatically restores the native frame rate in competitive, challenge, or otherwise restricted scenarios, and enables a higher frame rate only in ordinary exploration scenarios. Do not combine this feature with macros or other cheating tools to disrupt game balance.

---

## ⚙️ Settings

### Basic Settings

Path: Sidebar ⚙️ Settings → Launch & paths / Compatibility & recovery

| Option | Description |
|---|---|
| DLL version | If you hit a "Disconnected from server" or "Illegal tool detected" error, try switching versions |
| Error-prevention methods | Intercept / Stealth / Twin / Inheritance can be combined; Twin is inactive while Inheritance is enabled |
| Traffic Interception mode | Basic mode (does not affect other apps' networks) / Enhanced mode (stronger, but affects apps such as WeChat) |
| Manual game launch | After preparation, launch the game manually within the 15-second countdown shown in the interface |
| Launch delay | Wait time before the game auto-launches, range 1–7000 ms, default 1000 ms |
| Show GIMI warnings | Controls GIMI warning output for troubleshooting (off by default); follow the interface's compatibility notices for Inheritance |
| Automatic recovery | Optionally enable the "Void Engine" to detect and handle known errors, with configurable monitoring duration, response speed, and post-recovery actions |

### Frame Rate & Display

Path: Sidebar ⚙️ Settings → FPS & Display

Configure the target frame rate, window mode, monitor, resolution, HDR, and more. Enable the corresponding feature for its settings to take effect.

- **FPS-only mode**: Adjusts the frame rate without loading mods.
- **Manual game launch**: Applying window mode, resolution, and other display settings through the launcher is not supported.

### Extensions

Path: Sidebar 🔌 Extensions

**Custom plugins**:

Add `.dll` plugins that load at game launch or `.exe` plugins that run before, at, or after game launch, with configurable timing offsets and individual launch arguments.

**Steps**: **Add plugin** → choose DLL / EXE → enter a path or **Browse** for a file → configure timing and arguments as needed → **Save**

**Order and enable/disable**: Drag the handle on the left to reorder plugins and use each switch to enable or disable them. List changes are saved automatically and apply to subsequent launches. Disabling a plugin does not delete its file or unload it from an already running game.

> ⚠️ **Note**:
> - GIML does not verify whether a plugin is legitimate. Please ensure compliance yourself; any loss caused by a plugin is the user's responsibility.
> - If a plugin doesn't work / misbehaves / is incomplete under GIML, it is incompatible — please remove it.

### 🎨 Theme Settings

- **Path**: Sidebar 🎨 Personalization, or the Personalization button on the home page.
- **Preset themes**: Selected automatically according to each theme's availability dates by default. Enable Custom theme to choose an available theme or pick one randomly at each launch.
- **Custom background**: Applies to the entire window and supports a single image, an image folder, or a local MP4 / WebM video. Image folders can rotate randomly or by name; videos loop without sound.
- **Appearance**: Preview adjustments to background blur, mask, brightness, and colors, with a separate setting for softening settings pages.
- **Interface language**: Choose Simplified Chinese, English, or the system language. Changes are saved automatically and take effect after restarting the launcher.

### 📊 Playtime Statistics

- **Path**: Sidebar 📊 Statistics, or the playtime button on the home page.
- **Review records**: View playtime summaries, a play calendar, trends, and session history.
- **Continued tracking**: After launch completes, tracking continues until the game exits even if GIML closes; system sleep time is excluded.
- **Scope**: Includes login, loading, background running, and idle time. Only observed game runtime is recorded, without backfilling past playtime; records are encrypted and stored only on this device.

### Announcements, Help & Updates

- **Announcements**: Click the bell in the upper-right corner to read announcements and their full details.
- **Help**: Search and browse categorized FAQs in the sidebar Help page, including bundled or cached content while offline.
- **Updates**: Check for new versions in the sidebar Updates page, with pause/resume, resumable downloads, and proxy support. Failed downloads automatically try another source.

---

## 🚀 Launching GIML Automatically from the Command Line

> For advanced users — create a shortcut or batch script for one-click launching.

**Create a shortcut**:
1. Right-click the desktop → New → Shortcut
2. Set the target to `"D:\LauncherPath\GIML.exe" --auto-launch` (replace with your actual path)
3. Right-click the shortcut → Properties → Advanced → tick "Run as administrator"

**Example batch script**:
```batch
@echo off
cd /d "D:\LauncherPath"
GIML.exe --auto-launch
```

> ⚠️ Make sure you have completed all configuration in the UI before using this. If anything is misconfigured, the launcher will show an error and stop.

---

## ❓ FAQ

### Launch & Permissions

<details>
<summary><b>It says "Administrator privileges required"</b></summary>

Right-click the program → Run as administrator.
</details>

<details>
<summary><b>I'm already running as administrator but still get "Failed to create symbolic link"</b></summary>

Check whether the file system of the drive the launcher is on is NTFS. If not, move the launcher to an NTFS drive.
</details>

<details>
<summary><b>Nothing happens when I run GIML</b></summary>

Check the following in order:
1. Make sure the release archive is fully extracted and the launcher is on an NTFS drive
2. Check Windows Security → Protection history for blocked files; only address a suspected false positive after confirming the files came from an official channel
3. Update your graphics drivers, including the integrated GPU driver if your device uses one

If it still doesn't work, your current device is not supported by GIML.
</details>

<details>
<summary><b>A Windows Defender allowlist request dialog appears</b></summary>

Some launcher behavior may trigger security software. Confirm the program's official source and review the detection details before deciding whether to allow it or add an exception. Disabling all security protection is not recommended.
</details>

### Errors & Protection

<details>
<summary><b>I get a "Disconnected from server" or "Illegal tool detected" error</b></summary>

Try the following in order:
1. Disable all antivirus software and make sure all three error-prevention methods are checked. If an error occurs, re-enter the game (do not close the process) and observe again
2. Switch the DLL version in Settings → Basic; prefer higher version numbers (such as 0.7.0, 0.6.8)
3. Restart your device, clear the error cache (find a tool yourself), repair the client, keep background programs clean (no mod manager programs), disable the FPS unlock and automatic recovery features, and try again
</details>

<details>
<summary><b>What's the difference between the four error-prevention methods?</b></summary>

| Method | Characteristics |
|---|---|
| Intercept | Filters transmitted traffic |
| Stealth | Traditional approach, stable and reliable |
| Twin | Lighter, faster to start, highly targeted |
| Inheritance | A newer compatibility method; cannot take effect together with Twin and is incompatible with 3DMigoto mode. **It may cause crashes with manual launch; try disabling it before retrying** |

Follow the interface's compatibility notices when choosing a combination; do not force all methods to run together.
</details>

<details>
<summary><b>Why can't Inheritance and Twin be enabled at the same time?</b></summary>

The two cannot take effect together. While Inheritance is enabled, Twin is grayed out and its previous selection is retained, but it is inactive for that launch. Disable Inheritance to adjust Twin again.
</details>

<details>
<summary><b>What's the difference between Basic and Enhanced mode for Traffic Interception?</b></summary>

| Mode | Characteristics |
|---|---|
| Basic | Doesn't affect other apps' networks; moderate effectiveness |
| Enhanced | More effective, but affects the network of apps such as WeChat |

Basic mode is the default. If Basic still produces errors, switch to Enhanced. **Enhanced mode does not need to be paired with Huorong interception.**
</details>

<details>
<summary><b>The launcher reports it is incompatible with the game version</b></summary>

Try the following in order:

1. **Check the game path and version** — Make sure the correct game executable is selected and update GIML to a version that supports your client version.
2. **Handle certificate issues as prompted** — If version verification reports a system certificate anomaly, use the automatic repair provided by the launcher
3. **Check the game files** — Verify or repair the game files through the official launcher and retry; if it is still incompatible, report it through an official channel

</details>

<details>
<summary><b>It keeps showing a GIML violation notice</b></summary>

If the notice says streaming software (such as OBS, Livehime/直播姬, etc.) was detected, end the stream and completely close the related processes before restarting. This launcher must not be used in a live-streaming environment.

If the notice says your device is restricted or banned, read the specific message and report it through an official channel; closing streaming software does not automatically lift a ban
</details>

### Mods & Game

<details>
<summary><b>Mods don't show up after launch</b></summary>

Make sure FPS-only mode is disabled, the loader path and mod files are complete, and no incompatible AI frame-interpolation feature is enabled.
</details>

<details>
<summary><b>GIMI's green overlay text is missing</b></summary>

Disable Inheritance.
</details>

<details>
<summary><b>I can't find / I lost the data GIMI produced</b></summary>

Runtime data is under `loader/X-GIMI` (GIMI) or `loader/3DM-GIMI` (3DMigoto) in the launcher directory. Some contents link to the original loader folder, so check the actual file location. The old home-page "Working Directory" button is no longer present in 4.0.0.
</details>

<details>
<summary><b>The game window disappears / the game crashes</b></summary>

- With manual launch, try disabling Inheritance first
- An incompatible mod is in use — please track it down and remove it
- Move the launcher directory up one level. For example, if it was previously D:\1\2\GIML, move it up to D:\1\GIML
- d3dx.ini is misconfigured — use the official XXMI-GIMI or 3DMigoto-GIMI config files, not a third-party bundle
</details>

### Frame Rate & Display

<details>
<summary><b>What frame rate should I set?</b></summary>

We recommend matching your monitor's refresh rate: 60Hz→60FPS, 144Hz→144FPS, 240Hz→240FPS. The program automatically caps it at your monitor's maximum refresh rate.
</details>

<details>
<summary><b>The frame rate automatically drops in combat scenes</b></summary>

If frame-rate adjustment is enabled, the program automatically restores the native frame rate in competitive, challenge, or otherwise restricted scenarios, and enables a higher frame rate only in ordinary exploration scenarios. Do not combine this feature with macros or other cheating tools to disrupt game balance.
</details>

<details>
<summary><b>Monitor-related issues</b></summary>

- **Launch fails after unplugging a monitor** — recheck the monitor and resolution in Settings → FPS & Display, then retry
- **Fewer resolutions after switching monitors** — this is normal; the program filters the available options based on the current monitor
- **UI glitches at high resolution** — check the scaling ratio in Windows display settings
</details>

---

## 👨‍💻 Project Info

| Item | Info |
|---|---|
| Name | GIML (Generic Interoperability Mod Launcher) |
| Version | [![Latest release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHN-HelloWorld%2FGIML%2Freleases%2Flatest&query=%24.tag_name&label=version&color=blue&cacheSeconds=300)](https://github.com/CHN-HelloWorld/GIML/releases/latest) |
| Author | Aether |
| License | Proprietary License |
| Last updated (UTC) | [![Latest release publication time](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FCHN-HelloWorld%2FGIML%2Freleases%2Flatest&query=%24.published_at&label=updated&color=brightgreen&cacheSeconds=300)](https://github.com/CHN-HelloWorld/GIML/releases/latest) |

<!-- Both badges read tag_name / published_at from GitHub /releases/latest. Publishing a new latest stable release updates them automatically, subject to badge and GitHub image caching. -->

## 🤝 Feedback & Support

- **GitHub Issues**: [Report an issue or suggestion](https://github.com/CHN-HelloWorld/GIML/issues)
- **QQ Group**: [1075913947](https://qm.qq.com/q/qYrUfeigeI)

## 📜 License

This software is proprietary (closed-source) and is provided for personal study, research, and non-commercial use only. See the [LICENSE](LICENSE) file for details.

- ✅ Completely free; commercial use is prohibited
- ✅ If you paid for it, use this notice to request a refund
- ⚠️ Resale and disguised charges for "remote assistance", "paid installation", or "error fixing" are prohibited. Follow the usage rules; violations may result in device restrictions or bans, or even the project being discontinued
- ⚠️ Decompiling, modifying, or creating derivative works is prohibited
- ⚠️ Please use it discreetly; large-scale promotion is strictly prohibited

> **Disclaimer**: This tool is for study and research only. Using mods may violate the game's terms of service; use at your own risk. We do not encourage using mods on official servers and recommend using them only on private servers.

---

## 💝 Support the Developer

**⚠️ This launcher depends on the game's ecosystem — please prioritize supporting the game over this launcher!**

If you find this project helpful, you can support the developer in the following ways:

<p align="center">
  <img src="Appreciation code.png" alt="Donation QR code" width="300">
</p>

<p align="center">
  <em>Your support keeps us updating!</em>
</p>
