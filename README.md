# AirPlay Receiver for Windows

Show your iPhone or iPad screen on your Windows PC, with sound. Free, no app needed on the phone.

**[Download for Windows 10 and 11](https://github.com/Ariazonaa/airplay-receiver/releases/latest)** · [Deutsch](README.de.md)

[![CI](https://github.com/Ariazonaa/airplay-receiver/actions/workflows/ci.yml/badge.svg)](https://github.com/Ariazonaa/airplay-receiver/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Ariazonaa/airplay-receiver)](https://github.com/Ariazonaa/airplay-receiver/releases/latest)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

<p align="center">
  <img src="docs/images/mirroring-browser.png" alt="An iPhone mirroring a web browser into the AirPlay Receiver window" width="260">
  <img src="docs/images/mirroring-nas.png" alt="An iPhone mirroring a NAS app into the AirPlay Receiver window" width="260">
  <img src="docs/images/mirroring-control-center.png" alt="An iPhone mirroring its Control Center into the AirPlay Receiver window" width="260">
</p>
<p align="center"><sub>A real iPhone, mirrored to the PC. The window is sized to the phone and has no borders.</sub></p>

## Getting started

1. Download `airplay-receiver-...-setup.exe` from the [latest release](https://github.com/Ariazonaa/airplay-receiver/releases/latest) and run it.
2. Start **AirPlay Receiver** from the Start menu.
3. On the iPhone or iPad, open Control Center, tap **Screen Mirroring** and choose the name of your PC.

The phone and the PC have to be in the same network.

Windows shows "Windows protected your PC" on the first start because the setup is not signed. Click **More info** and
then **Run anyway**.

**Without installing:** download the ZIP instead, extract it and start `airplay.exe`. Click **Add firewall rule** at the
bottom of the window once and confirm the Windows prompt.

## What it can do

- Mirror the screen of an iPhone or iPad with sound
- Take screenshots (PNG) and record the screen with sound (MP4)
- Run in fullscreen or stay on top of other windows
- Decode the video on the graphics card
- Switch between low latency for games and a smooth mode for videos
- Work without iTunes or Apple Bonjour
- German and English interface

## If it doesn't work

**The PC doesn't show up on the iPhone**

- Check that both are in the same network. Guest Wi-Fi often blocks connections between devices.
- With a VPN on the PC, allow local network access. In Mullvad the setting is called "Local network sharing".
- With the ZIP version, the firewall rule belongs to one location. Add it again after moving the folder.

**The picture stays black**

Netflix, Disney+, Apple TV+ and similar apps are copy-protected and usually only show black. This can't be changed.

**"Port 7000 is in use"**

The receiver or another AirPlay program is already running. Close it first.

If none of this helps, please [open an issue](https://github.com/Ariazonaa/airplay-receiver/issues) and attach the log from
`%LOCALAPPDATA%\airplay\logs\airplay.log`. Take out anything private first.

## Using it

![The waiting screen with the receiver name and the PC's address](docs/images/en-idle.png)

| Key | Action |
|---|---|
| F11 | Fullscreen on and off |
| Esc | Leave fullscreen |
| Ctrl+T | Always on top on and off |
| F9 | Screenshot |
| F10 | Start and stop recording |

The **Settings** button is at the top right and appears when you move the mouse. There you can change the mode, the
language, the folders and the name of the receiver, and show statistics.

![The settings](docs/images/en-settings.png)

### Modes

- **Low latency** (default): every picture is shown at once and the sound has a buffer of about 60 ms. For games and for
  using the phone.
- **Smooth**: picture and sound run in sync with a delay you can set from 100 to 500 ms (default 200 ms). For videos.

### Where files go

- Screenshots: `Pictures\AirPlay\AirPlay_YYYY-MM-DD_hh-mm-ss.png`
- Recordings: `Videos\AirPlay\AirPlay_YYYY-MM-DD_hh-mm-ss.mp4`, after rotating the device `…_teil2.mp4` etc.
- Settings: `%APPDATA%\airplay\config.json`
- Log (incl. diagnostic lines every 2 s, in German): `%LOCALAPPDATA%\airplay\logs\airplay.log`

The folders can be changed in the settings.

### Known limits

- One device at a time; a newly connected device takes over.
- Mac as a source, audio-only receiving (PC as speaker) and URL casting are not supported.
- In portrait the iPhone only sends 498×1080 because it scales into the announced 1080p frame.

## Latency

Measured from the log (iPhone19,7, Ethernet, 2026-11-20):

| Mode | Audio buffer | Picture |
|---|---|---|
| Low latency | 53–81 ms | immediately on arrival |
| Smooth (200 ms) | 187–205 ms | in sync with audio |

## Building

1. Install MSYS2 (`winget install MSYS2.MSYS2`), then in the MSYS2 shell:
   `pacman -S --needed git mingw-w64-ucrt-x86_64-{toolchain,libatomic,rust,clang,pkgconf,openssl,libplist,ffmpeg,curl,sdl3}`
   (the MSYS2 packages `ffmpeg` and `curl`, which it needs to start, are only used by the tests as a command-line tool; the program links its own FFmpeg build).
2. Build FFmpeg once before the first build (FFmpeg 9.1 with only the components the program uses, static, into `build/ffmpeg-9.1`; takes a few minutes):
   `pacman -S --needed make diffutils mingw-w64-ucrt-x86_64-nasm`, then from PowerShell in the project folder
   `C:\msys64\msys2_shell.cmd -ucrt64 -defterm -no-start -here -c "scripts/build-ffmpeg.sh"`.
   The script downloads the source tarball, checks its SHA256 and does nothing if the build is already there.
3. From PowerShell in the project folder:
   - Build + clippy (`cargo build`): `C:\msys64\msys2_shell.cmd -ucrt64 -defterm -no-start -here -c "scripts/build.sh"`
   - Tests: `cargo test` in the UCRT64 shell (`AIRPLAY_CI=1 cargo test` on a machine without a hardware GPU or network, the affected tests then report a skip).
   - Optional: run the tests in a Windows Sandbox instead of on the host (no firewall prompts, no announcements on your network): `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\sandbox.ps1 test`. Needs Windows Sandbox with the `wsb` CLI (Windows 11 Pro/Enterprise).
   - Program folder `dist\airplay`: `C:\msys64\msys2_shell.cmd -ucrt64 -defterm -no-start -here -c "scripts/bundle.sh"`
   - Installer `dist\airplay-receiver-<tag>-setup.exe` (needs [Inno Setup 6](https://jrsoftware.org/isinfo.php), e.g. `winget install JRSoftware.InnoSetup`, and `dist\airplay` from the previous step): `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\build-installer.ps1 [-Version x.y.z] [-Tag <tag>]`

For troubleshooting without a window there is `airplay-probe.exe` in the program folder (announces, accepts connections, shows packet counters).

### Development

`target\release\airplay.exe --demo docs\demo\demo.h264` (run in the project folder) plays a self-made demo video through the real pipeline (decoder, renderer, UI) without a phone, handy for testing the picture path; see [docs/demo/README.md](docs/demo/README.md) and `scripts/make-demo.ps1`.

## Contributing

Issues and pull requests are welcome and are usually answered within 3 days, see [CONTRIBUTING.md](CONTRIBUTING.md). If you use AI, see [AI_POLICY.md](AI_POLICY.md).

## Disclaimer

This project is not affiliated with or endorsed by Apple. “AirPlay” is a trademark of Apple Inc. The FairPlay handshake code comes from UxPlay/RPiPlay (“playfair”). Copy-protected streams are shown black. Use it only with your own devices.

## License

GPL-3.0, see [LICENSE](LICENSE). FFmpeg 9.1 (LGPL-2.1-or-later, built without GPL parts and without external codec libraries) is linked statically (built by `scripts/build-ffmpeg.sh`). The Corresponding Source of the bundled FFmpeg is available at https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz (unmodified release tarball, SHA256 `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`); this URL, the SHA256 and the full configure line are also in `licenses/FFmpeg-BUILD-INFO.txt` of the program folder, the license text in `licenses/FFmpeg-LGPL-2.1.txt`, FFmpeg's notes on files with their own terms in `licenses/FFmpeg-LICENSE.md`, and the copyright and permission notices of the compiled FFmpeg files under other permissive licenses (libjpeg/IJG, MIT, BSD, ISC) in `licenses/FFmpeg-NOTICES.txt`. This software is based in part on the work of the Independent JPEG Group. The AirPlay protocol core comes from [UxPlay](https://github.com/FDH2/UxPlay) v1.73.7 (GPL-3.0), see `third_party/uxplay/VENDORED.md`. egui is MIT/Apache-2.0 licensed; the fonts embedded by egui are under the Ubuntu Font Licence 1.0 (Ubuntu Light), MIT/Bitstream Vera License (Hack), MIT (egui icons from emoji-icon-font) and Noto Emoji (SIL OFL 1.1). The licenses of all Rust crates used are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). The license texts of egui and the fonts are in `third_party/licenses/`. `scripts/bundle.sh` copies them into the `licenses` folder of the program directory, together with `THIRD-PARTY-LICENSES.txt`, the GPL-3.0 of airplay and UxPlay, the FFmpeg files mentioned above, and the license texts of the bundled MSYS2 DLLs (`licenses/dll/`, mapping in `licenses/dll/PACKAGES.txt`).
