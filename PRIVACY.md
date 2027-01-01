# Privacy policy

For AirPlay Receiver for Windows from <https://github.com/Ariazonaa/airplay-receiver>, both the installer and the ZIP
version. Last changed: 1 January 2027.

The app is an independent project. It is not affiliated with, endorsed by or connected to Apple.

## In short

- The maintainer collects nothing. The app has no server and no account, and sends no statistics and no crash reports.
- Picture and sound go from your iPhone or iPad to your PC over your local network.
- The app itself does not connect to the internet. It does not look for updates.
- Screenshots and recordings are made only when you start them, and are saved only on your PC.

## What the app receives

When you choose the PC under Screen Mirroring, the iPhone or iPad sends:

- its screen and sound, for as long as you mirror. This includes everything visible on the screen, such as notifications.
  The app shows and plays it and does not save it, unless you take a screenshot or record.
- its name, model, device ID and network address. The app shows the name and writes these details to its log.

## What the app announces in your network

So that the iPhone or iPad can find the PC, the app announces itself in the local network while it is running. The
announcement holds the name of the receiver (at first the name of your PC, you can change it in the settings), the
PC's network name and address, an ID made from the address of its network adapter, a public key and the supported
features. Other devices in the same network can see it.

The firewall rule added by the setup, or by the button in the app, only allows connections from the local network.

## What is kept on your PC, and for how long

| File or folder | Holds | Kept |
| --- | --- | --- |
| `Pictures\AirPlay` | screenshots you take | until you delete them |
| `Videos\AirPlay` | recordings you make, with sound | until you delete them |
| `%APPDATA%\airplay\config.json` | the settings, with the receiver name, the network adapter and the folders | until you delete it |
| `%LOCALAPPDATA%\airplay\airplay.pem` | a key created by the app, which identifies the PC to your devices | until you delete it |
| `%LOCALAPPDATA%\airplay\logs` | what the app did, with the name, model, ID and network address of connected devices, the PC's name and address, and the paths of recordings. No picture and no sound | up to 5 files of about 5 MB each, then the oldest is deleted |

You can choose other folders for screenshots and recordings in the settings.

## Sharing

The maintainer receives no data from the app and so has none to share or sell. The app does not pass data on to anyone
else.

If you open an issue on GitHub, what you write and attach there is public. Look through the log before you attach it
and take out anything private.

## Deleting your data

Uninstalling the app removes the program and its firewall rule, but leaves the files listed above. To remove everything,
delete your screenshots and recordings and the folders `%APPDATA%\airplay` and `%LOCALAPPDATA%\airplay`.

## Changes and questions

Changes to this policy are made in this file, and its
[history](https://github.com/Ariazonaa/airplay-receiver/commits/main/PRIVACY.md) shows them. Questions are welcome as an
[issue](https://github.com/Ariazonaa/airplay-receiver/issues).
