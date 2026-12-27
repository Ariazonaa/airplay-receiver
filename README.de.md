# AirPlay-Empfänger für Windows

Zeigt den Bildschirm von iPhone oder iPad mit Ton auf dem Windows-PC. Kostenlos, auf dem Handy ist keine App nötig.

**[Download für Windows 10 und 11](https://github.com/Ariazonaa/airplay-receiver/releases/latest)** · [English](README.md)

[![CI](https://github.com/Ariazonaa/airplay-receiver/actions/workflows/ci.yml/badge.svg)](https://github.com/Ariazonaa/airplay-receiver/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Ariazonaa/airplay-receiver)](https://github.com/Ariazonaa/airplay-receiver/releases/latest)
[![Lizenz: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

<p align="center">
  <img src="docs/images/mirroring-browser.png" alt="Ein iPhone spiegelt einen Webbrowser in das Fenster des AirPlay-Empfängers" width="260">
  <img src="docs/images/mirroring-nas.png" alt="Ein iPhone spiegelt eine NAS-App in das Fenster des AirPlay-Empfängers" width="260">
  <img src="docs/images/mirroring-control-center.png" alt="Ein iPhone spiegelt sein Kontrollzentrum in das Fenster des AirPlay-Empfängers" width="260">
</p>
<p align="center"><sub>Ein echtes iPhone, auf den PC gespiegelt. Das Fenster ist auf Handyformat gezogen und hat keine Ränder.</sub></p>

## So geht's

1. `airplay-receiver-...-setup.exe` aus dem [neuesten Release](https://github.com/Ariazonaa/airplay-receiver/releases/latest) laden und ausführen.
2. **AirPlay Receiver** über das Startmenü starten.
3. Auf dem iPhone oder iPad das Kontrollzentrum öffnen, auf **Bildschirmsynchronisierung** tippen und den Namen des PCs
   auswählen.

Handy und PC müssen im selben Netzwerk sein.

Beim ersten Start meldet Windows „Der Computer wurde durch Windows geschützt“, weil das Setup nicht signiert ist. Auf
**Weitere Informationen** und dann auf **Trotzdem ausführen** klicken.

**Ohne Installation:** stattdessen die ZIP laden, entpacken und `airplay.exe` starten. Einmal unten im Fenster auf
**Firewall-Regel anlegen** klicken und die Windows-Abfrage bestätigen.

## Was es kann

- Bildschirm von iPhone und iPad mit Ton spiegeln
- Screenshots (PNG) und Aufnahmen mit Ton (MP4) machen
- Vollbild, oder immer im Vordergrund bleiben
- Das Bild auf der Grafikkarte dekodieren
- Niedrige Latenz für Spiele oder ein flüssiger Modus für Videos
- Läuft ohne iTunes und ohne Apple Bonjour
- Oberfläche auf Deutsch und Englisch

## Wenn es nicht klappt

**Der PC taucht auf dem iPhone nicht auf**

- Sind beide im selben Netzwerk? Ein Gäste-WLAN blockiert oft Verbindungen zwischen Geräten.
- Mit einem VPN auf dem PC den Zugriff auf das lokale Netzwerk erlauben. Bei Mullvad heißt das „Lokales Netzwerk teilen“.
- Bei der ZIP-Version gilt die Firewall-Regel nur für einen Ort. Nach dem Verschieben des Ordners neu anlegen.

**Das Bild bleibt schwarz**

Netflix, Disney+, Apple TV+ und ähnliche Apps sind kopiergeschützt und zeigen meist nur Schwarz. Das lässt sich nicht
ändern.

**„Port 7000 ist belegt“**

Der Empfänger oder ein anderes AirPlay-Programm läuft schon. Dieses zuerst beenden.

Hilft das alles nicht, bitte [ein Issue öffnen](https://github.com/Ariazonaa/airplay-receiver/issues) und das Log aus
`%LOCALAPPDATA%\airplay\logs\airplay.log` anhängen. Private Angaben vorher entfernen.

## Bedienung

![Der Wartebildschirm mit Empfängername und Adresse des PCs](docs/images/de-idle.png)

| Taste | Wirkung |
|---|---|
| F11 | Vollbild an und aus |
| Esc | Vollbild verlassen |
| Strg+T | Immer im Vordergrund an und aus |
| F9 | Screenshot |
| F10 | Aufnahme starten und stoppen |

Der Knopf **Einstellungen** ist oben rechts und erscheint, wenn du die Maus bewegst. Dort lassen sich Modus, Sprache,
Ordner und Name des Empfängers ändern und die Statistik einblenden.

![Die Einstellungen](docs/images/de-settings.png)

### Modi

- **Niedrige Latenz** (Standard): Jedes Bild wird sofort gezeigt, der Ton hat etwa 60 ms Puffer. Für Spiele und zum
  Bedienen.
- **Flüssig**: Bild und Ton laufen synchron, mit einer einstellbaren Verzögerung von 100 bis 500 ms (Standard 200 ms). Für
  Videos.

### Speicherorte

- Screenshots: `Bilder\AirPlay\AirPlay_JJJJ-MM-TT_hh-mm-ss.png`
- Aufnahmen: `Videos\AirPlay\AirPlay_JJJJ-MM-TT_hh-mm-ss.mp4`, nach dem Drehen des Geräts `…_teil2.mp4` usw.
- Einstellungen: `%APPDATA%\airplay\config.json`
- Log (inkl. Diagnosezeilen alle 2 s): `%LOCALAPPDATA%\airplay\logs\airplay.log`

Die Ordner sind in den Einstellungen änderbar.

### Bekannte Grenzen

- Ein Gerät zur Zeit; ein neu verbundenes Gerät übernimmt.
- Mac als Quelle, reiner Audio-Empfang (PC als Lautsprecher) und URL-Casting werden nicht unterstützt.
- Hochkant schickt das iPhone nur 498×1080, weil es in den gemeldeten 1080p-Rahmen skaliert.

## Latenz

Gemessen im Log (iPhone19,7, Ethernet, 2026-11-20):

| Modus | Ton-Puffer | Bild |
|---|---|---|
| Niedrige Latenz | 53–81 ms | sofort bei Ankunft |
| Flüssig (200 ms) | 187–205 ms | synchron zum Ton |

## Bauen

1. MSYS2 installieren (`winget install MSYS2.MSYS2`), dann in der MSYS2-Shell:
   `pacman -S --needed git mingw-w64-ucrt-x86_64-{toolchain,libatomic,rust,clang,pkgconf,openssl,libplist,ffmpeg,curl,sdl3}`
   (die MSYS2-Pakete `ffmpeg` und `curl`, ohne das es nicht startet, brauchen nur die Tests als Kommandozeilenwerkzeug; das Programm linkt einen eigenen FFmpeg-Build).
2. Vor dem ersten Bauen einmal FFmpeg bauen (FFmpeg 9.1 nur mit den benutzten Komponenten, statisch, nach `build/ffmpeg-9.1`; dauert einige Minuten):
   `pacman -S --needed make diffutils mingw-w64-ucrt-x86_64-nasm`, dann aus PowerShell im Projektordner
   `C:\msys64\msys2_shell.cmd -ucrt64 -defterm -no-start -here -c "scripts/build-ffmpeg.sh"`.
   Das Skript lädt den Quell-Tarball, prüft die SHA256 und tut nichts, wenn der Build schon da ist.
3. Aus PowerShell im Projektordner:
   - Bauen + Clippy (`cargo build`): `C:\msys64\msys2_shell.cmd -ucrt64 -defterm -no-start -here -c "scripts/build.sh"`
   - Tests: `cargo test` in der UCRT64-Shell (`AIRPLAY_CI=1 cargo test` auf einem Rechner ohne Hardware-GPU oder Netzwerk, die betroffenen Tests melden dann einen Skip).
   - Optional: die Tests statt auf dem Host in einer Windows Sandbox ausführen (keine Firewall-Abfragen, keine Ankündigungen im eigenen Netz): `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\sandbox.ps1 test`. Setzt Windows Sandbox mit der `wsb`-CLI voraus (Windows 11 Pro/Enterprise).
   - Programmordner `dist\airplay`: `C:\msys64\msys2_shell.cmd -ucrt64 -defterm -no-start -here -c "scripts/bundle.sh"`
   - Installer `dist\airplay-receiver-<tag>-setup.exe` (braucht [Inno Setup 6](https://jrsoftware.org/isinfo.php), z. B. `winget install JRSoftware.InnoSetup`, und `dist\airplay` aus dem vorigen Schritt): `powershell -NoProfile -ExecutionPolicy Bypass -File scripts\build-installer.ps1 [-Version x.y.z] [-Tag <tag>]`

Zur Fehlersuche ohne Fenster gibt es `airplay-probe.exe` im Programmordner (kündigt an, nimmt Verbindungen an, zeigt Paketzähler).

### Entwicklung

`target\release\airplay.exe --demo docs\demo\demo.h264` (im Projektordner ausgeführt) spielt ein selbst erzeugtes Demo-Video ohne Handy durch die echte Pipeline (Dekoder, Darstellung, Oberfläche), praktisch zum Testen des Bildwegs; siehe [docs/demo/README.md](docs/demo/README.md) und `scripts/make-demo.ps1`.

## Mitmachen

Issues und Pull Requests sind erwünscht und werden in der Regel innerhalb von 3 Tagen bearbeitet, siehe [CONTRIBUTING.md](CONTRIBUTING.md). Wer KI benutzt, findet die Regeln in [AI_POLICY.md](AI_POLICY.md) (Englisch).

## Hinweis

Dieses Projekt steht in keiner Verbindung zu Apple und wird von Apple nicht unterstützt oder empfohlen. „AirPlay“ ist eine Marke von Apple Inc. Der Code für den FairPlay-Handshake stammt aus UxPlay/RPiPlay („playfair“). Kopiergeschützte Streams werden schwarz angezeigt. Nur mit eigenen Geräten verwenden.

## Lizenz

GPL-3.0, siehe [LICENSE](LICENSE). FFmpeg 9.1 (LGPL-2.1-or-later, ohne GPL-Teile und ohne externe Codec-Bibliotheken gebaut) ist statisch gelinkt (gebaut von `scripts/build-ffmpeg.sh`). Der vollständige Quellcode („Corresponding Source“) des gebündelten FFmpeg ist unter https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz erhältlich (unveränderter Release-Tarball, SHA256 `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`); diese URL, die SHA256 und die vollständige Configure-Zeile stehen auch in `licenses/FFmpeg-BUILD-INFO.txt` im Programmordner, der Lizenztext in `licenses/FFmpeg-LGPL-2.1.txt`, FFmpegs Hinweise zu Dateien mit eigenen Bedingungen in `licenses/FFmpeg-LICENSE.md` und die Copyright- und Erlaubnistexte der kompilierten FFmpeg-Dateien unter anderen freizügigen Lizenzen (libjpeg/IJG, MIT, BSD, ISC) in `licenses/FFmpeg-NOTICES.txt`. This software is based in part on the work of the Independent JPEG Group. (Dieses Programm beruht teilweise auf der Arbeit der Independent JPEG Group.) Der AirPlay-Protokollkern stammt aus [UxPlay](https://github.com/FDH2/UxPlay) v1.73.7 (GPL-3.0), siehe `third_party/uxplay/VENDORED.md`. egui steht unter MIT/Apache-2.0; die von egui eingebetteten Schriften unter der Ubuntu Font Licence 1.0 (Ubuntu Light), MIT/Bitstream-Vera-Lizenz (Hack), MIT (egui-Icons aus emoji-icon-font) und Noto Emoji (SIL OFL 1.1). Die Lizenzen aller verwendeten Rust-Crates stehen in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). Die Lizenztexte von egui und den Schriften liegen in `third_party/licenses/`. `scripts/bundle.sh` kopiert sie in den Ordner `licenses` des Programmverzeichnisses, zusammen mit `THIRD-PARTY-LICENSES.txt`, der GPL-3.0 von airplay und UxPlay, den genannten FFmpeg-Dateien und den Lizenztexten der gebündelten MSYS2-DLLs (`licenses/dll/`, Zuordnung in `licenses/dll/PACKAGES.txt`).
