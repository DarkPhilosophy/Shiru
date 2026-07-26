<p align="center">
	<a href="https://github.com/RockinChaos/Shiru">
		<img src="../.github/docs/assets/logo_filled.svg" width="400" alt="Shiru">
	</a>
</p>
<h4 align="center"><b>A personal anime library manager for watching and tracking your collection in real time. Lightweight, powerful, and paws-itively fast. No waiting required!</b></h4>

<p align="center">
  <a href="https://github.com/RockinChaos/Shiru/wiki/">📚 Wiki</a> •
  <a href="https://github.com/RockinChaos/Shiru/wiki/features/">✨ Features</a> •
  <a href="https://github.com/RockinChaos/Shiru/wiki/faq/">❓ FAQ</a> •
  <a href="#-building--development">🔧 Building & Development</a> •
  <a href="https://github.com/RockinChaos/Shiru/releases/latest/">⬇️ Download</a>
</p>
<p align="center">
  <a href="https://github.com/RockinChaos/Shiru/releases/latest/"><img alt="Downloads" src="https://img.shields.io/github/downloads/RockinChaos/Shiru/total?style=flat-square"></a>
  <a href="https://github.com/RockinChaos/Shiru/releases/latest/"><img alt="Latest Release" src="https://img.shields.io/github/v/release/RockinChaos/Shiru?style=flat-square"></a>
  <a href="https://github.com/RockinChaos/Shiru/commits"><img alt="Last Commit" src="https://img.shields.io/github/last-commit/RockinChaos/Shiru?style=flat-square"></a>
  <a href="https://github.com/RockinChaos/Shiru/stargazers"><img alt="Stargazers" src="https://img.shields.io/github/stars/RockinChaos/Shiru?style=flat-square"></a>
  <a href="../LICENSE"><img alt="License: GPLv3" src="https://img.shields.io/github/license/RockinChaos/Shiru?style=flat-square"></a>
</p>

https://github.com/user-attachments/assets/3ff100f0-e008-4ff5-88f5-ad4290863f96

## 📃 **About**

**Shiru** is a feature-rich anime library manager built around speed, control, and a seamless viewing experience, with full mobile support. Your files play directly for near-instant playback, giving you full native video performance with no transcoding and no compression.

> [!IMPORTANT]
> This application **does not host, distribute, or provide media content**.
>
> Shiru is intended solely as a **personal media library manager** for organizing, tracking, and playing content that you **legally own**. Users are responsible for ensuring that all media content used with this application has been **legally** obtained and that its use complies with all applicable **copyright laws**.

## 💻 Supported Platforms
- 🪟 Windows
- 🐧 Linux
- 🍎 macOS (Apple Silicon & Intel)
- 📱 Android 7.0+ (Nougat)
- 📺 Android TV 7.0+ *(remote navigation is a work in progress; mouse, keyboard, or touch recommended)*

## ✨ Key Features:
- 🪄 **AniList & MyAnimeList Integration** - manage your lists, auto-track progress, rate and score anime, and explore related series, all without leaving the app
- 🎤 **Dub-first support** - Shiru tracks both dub and sub release schedules independently, with a Prefer Dubs setting that hides series from continue watching until the next dubbed episode is available
- 🔔 **Real-time release notifications** - instant alerts for new sub, dub, and hentai episode releases, including delayed and batch announcements
- 💬 **Full subtitle support** - softcoded and external subtitles (VTT, SSA, ASS, SUB, TXT) with per-series subtitle memory, CJK glyph fallback, and in-player track cycling
- 🌐 **Extension support** - optionally bring your own content sources, such as a personal media server, directly into the app
- 📱 **Full mobile support** - a complete Android experience with landscape/portrait support, immersive full-screen, external player integration, and progress tracking
- 🎮 **Fully customizable keybindings** - drag-and-drop keybind editor with extensive default shortcuts for playback, subtitles, navigation, and more
- 📡 **Offline support** - your library, watch history, and previously loaded media are fully accessible offline, with local file playback and media resolving working entirely without an internet connection
- 🎭 **Multiple profiles** - separate libraries, settings, and watch lists per profile, with optional cross-profile sync as you watch
- 🖥️ **Discord Rich Presence** - shows what you're watching, your current progress, and paused/browsing states

## 🎥 Anime Features:

### 🪄 AniList & MyAnimeList Integration
- Filter by name, genres, tags, season, year, format, and status
- Manage your watching and planning lists with a built-in list editor
- Automatically mark episodes as completed after watching
- Watch trailers and previews directly in the app
- Rate, score, and explore related anime and recommendations
- Image search to find and identify anime by picture
- Fully customizable home page with user-built sections based on custom genres, tags, and search queries
- *Sequels You Missed* and *Stories You Missed* home sections to catch up on related entries

### 🎤 Dub & Sub Tracking
Shiru has one of the most thorough dub tracking systems available. Each series independently tracks its sub and dub release schedules, with per-episode audio labels showing exactly what is available and when.

- **Prefer Dubs** - a setting that hides series from continue watching if your progress matches the latest aired dub
- **Dubbed Audio filter** - filters the search page to only show dubbed series, and toggles the airing schedule to show dub air times instead of sub air times for currently airing dubbed series
- **Dub, Sub, and Hentai release feeds** - live feeds sorted by newest release so you never miss a drop
- **Dub and Sub notifications** - separate scheduling and tracking for both, including delayed, indefinitely delayed, and batch release announcements
- Audio labels on cards, episode lists, and the banner showing Dub, Sub, or Dual Audio status

### 🌐 Extension-Based Content Fetching *(Optional)*
Out of the box, Shiru plays files you already have locally. Extensions unlock additional content fetching for **legally owned** media, such as accessing your own personal media server remotely.

- Automatic series and episode detection from file names
- Support for custom RSS feeds and resolution preferences
- Adjustable network speeds
- Dynamic extension loading, with results appearing as each extension completes rather than waiting for all to finish
- Design and use custom [extensions](https://github.com/RockinChaos/Shiru/wiki/Extensions) to connect your own content sources

### 🔔 Notifications
- Real-time alerts for new sub, dub, and hentai episodes
- Delayed and indefinitely delayed episode notifications
- Series announcement notifications for upcoming anime
- In-app notification tray that tracks all alerts regardless of system notification settings
- Notifications are auto-marked as read when the relevant episode is watched
- Notification filtering by list status, so you only get alerted for what you care about
- Optional prefer dubs setting that ensures you are only notified when a dubbed episode is available, falling back to sub only if no dub exists for the series

## 🎬 Video Playback Features

### 💬 Subtitle Support
- Softcoded and external subtitles: VTT, SSA, ASS, SUB, TXT
- Per-series subtitle memory, with your preferred track saved per source, so your choice carries over automatically
- CJK glyph fallback using Noto Sans for missing characters
- Subtitle file selector directly in the player
- Cycle through subtitle tracks with a single key

### 📺 Playback
- Near-instant local file playback with no transcoding or compression
- Automatic thumbnail generation as files buffer, making timeline scrubbing easy even without chapters
- Chapter-aware seekbar with progress indicators and skippable sections (OP, ED, recap, filler)
- Filler and recap detection with a prompt to skip or continue
- Autoplay next episode with fast episode transitions
- Multi-audio track support with descriptive labels
- Picture-in-Picture (PiP) mode
- Miniplayer with drag, resize, and auto-hide on pause
- Volume boost beyond 100% (desktop)
- Discord Rich Presence showing title, episode, and playback progress
- External player support on both Android and desktop
- Built-in file manager for viewing all files, with the ability to manually correct misidentified series names and episode numbers

### 🎮 Keybindings

All keybinds are fully customizable via drag-and-drop in the keybinds UI (`` ` ``).

| Key | Action                             |
|-----|------------------------------------|
| `S` | Skip opening (seek forward 90s)    |
| `R` | Seek backwards 90s                 |
| `→` / `←` | Seek forward / backward 2 seconds  |
| `↑` / `↓` / `Scroll` | Increase / decrease volume         |
| `M` | Mute                               |
| `C` | Cycle subtitle tracks              |
| `F` | Toggle fullscreen                  |
| `P` | Toggle Picture-in-Picture          |
| `N` / `B` | Next / previous episode or file    |
| `O` | View anime details                 |
| `V` | Toggle volume limit boost          |
| `[` / `]` | Increase / decrease playback speed |
| `\` | Reset playback speed               |
| `I` | Show video stats                   |
| `H` | Open file manager                  |
| `,` / `Shift+,` | Subtitle delay -0.1s / -1.0s       |
| `.` / `Shift+.` | Subtitle delay +0.1s / +1.0s       |
| `` ` `` | Open keybinds editor               |

## ⚙️ **Installation**

### 🐧 **Linux Installation**:

#### Arch:
```bash
paru -S shiru
```

Or if you use yay:

```bash
yay -S shiru
```

#### Debian/Ubuntu:
1. 🔗 Download the `linux-Shiru-version.deb` from the [releases page](https://github.com/RockinChaos/Shiru/releases/latest).
2. 📦 Install using the package manager:

    ```bash
    apt install linux-Shiru-*.deb
    ```

---

### 🖥️ Windows Installation:
#### Option 1: 💨 Install via Winget
For Windows 10 **1809** or later, or Windows 11:
```bash
winget install shiru
```

#### Option 2: 🔄 Installer or Portable Version
1. 🔗 Download from the [releases page](https://github.com/RockinChaos/Shiru/releases/latest):
   - **Installer:** `win-Shiru-vx.x.x-installer.exe`
   - **Portable:** `win-Shiru-vx.x.x-portable.exe` *(No installation required, just run it)*

## 🔧 Building & Development

Credit to [NoCrypt](https://github.com/NoCrypt) for doing the legwork on this.

### 📋 Requirements

- [Nub](https://github.com/nubjs/nub) 0.6 or newer
- Node.js 22.21.1
- Visual Studio 2022 (Windows desktop builds only)
- Docker with WSL (Android native dependency builds on Windows)
- Android Studio with Android SDK 34 and ADB (Android builds only)
- Java 21 JDK (Android builds only)

Nub is the supported package manager for this repository. The workspace definition,
dependency overrides, trusted build scripts, and package patches are declared in the
root `package.json`; `nub.lock` is the source of truth for reproducible installs.

### 📦 Install the workspace

Clone the repository and install all workspace dependencies from its root:

```bash
git clone https://github.com/DarkPhilosophy/Shiru.git
cd Shiru
nub install --frozen-lockfile
```

Use `--frozen-lockfile` for normal development and CI. When intentionally changing
dependencies, update the manifest and run `nub install` to refresh `nub.lock`.

### 💻 Desktop development (Electron)

Start the Electron development build:

```bash
cd electron
nub run start
```

This performs an initial Webpack build, starts the development server at
`http://localhost:5000`, and launches Electron with file watching enabled.

Create a desktop release build:

```bash
nub run build
```

### 📱 Android development (Capacitor)

Configure the Android SDK and Java 21 before running Capacitor. The paths below are
the usual Linux defaults; adjust them for your installation:

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export JAVA_HOME="/path/to/jdk-21"
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/platform-tools:$PATH"
```

Check the local Android toolchain:

```bash
cd capacitor
nub exec cap doctor
```

Build the bundled native Node.js dependencies once, or whenever they change:

```bash
# Linux
nub run build:native

# Windows
nub run build:native-win
```

Docker is required for these native dependency builds.

Connect a physical device or emulator, confirm that ADB sees it, and start the
development application:

```bash
adb devices -l
nub run dev:start
```

`dev:start` first creates a complete Webpack build, then starts the Webpack watcher
and the Capacitor deployment in parallel. After deployment it also configures
`adb reverse tcp:5001 tcp:5001`, allowing the Android WebView to reach the local
development server.

#### Running with Waydroid

Start the Waydroid UI so its container remains active, find its IP address, and
connect it to ADB:

```bash
waydroid show-full-ui
waydroid status
adb connect <WAYDROID_IP>:5555
adb devices -l

cd capacitor
nub run dev:start
```

If Capacitor reports `No devices found`, reconnect the Waydroid address shown by
`waydroid status`. If the Android WebView reports `ERR_CONNECTION_REFUSED`, verify
that the Webpack server is listening on port `5001` and reapply the tunnel:

```bash
adb reverse tcp:5001 tcp:5001
```

Generate Android launcher assets when needed:

```bash
nub run build:assets
```

Open the native project in Android Studio:

```bash
nub exec cap open android
```

Create an unsigned Android release build:

```bash
nub run build:app
nub exec cap sync android
cd android
./gradlew assembleRelease
```

The resulting APK under `android/app/build/outputs/apk/release/` is not
[signed](https://github.com/NoCrypt/sign-android).

---
## 📜 License

This project follows the [GPLv3 License](../LICENSE).
