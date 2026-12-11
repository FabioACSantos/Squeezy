<p align="center"><img src="assets/squeezy-icon.svg" width="112" alt="Squeezy"></p>

# Squeezy

Squeezy is a free Windows app for archiving finished video footage. It finds folders whose clips are still at camera bitrates, converts them into high-quality HEVC proxies with ffmpeg, checks every proxy, and only then lets the originals go.

**[Download Squeezy](https://github.com/FabioACSantos/Squeezy/releases/latest)** (latest: 1.1) · [User guide](docs/user-guide.md) · English and Portuguese

## What it does

- **Audit**: scans your project folders and reads only the first and last clip of each one, so large archives are checked quickly. Folders are grouped into *needs conversion*, *maybe* and *already archived*, with a filter that hides recent jobs.
- **Convert**: encodes every clip of the folders you pick to HEVC. 10-bit is kept, and the resolution is either kept or capped at 4K or 1080p. The bitrate follows the picture size and never exceeds a share of the original's bitrate.
- **Verify before touching originals**: each proxy must exist, not be empty and have the same duration before anything moves.
- **Your choice for originals**: move them to a `DLT` folder and delete them later from History after reviewing, or keep them where they are, with the proxies in a `proxies` subfolder.
- **Hardware or software encoding**: AMD (`hevc_amf`), NVIDIA (`hevc_nvenc`), Intel (`hevc_qsv`) or software (`libx265`, any PC, slower). *Automatic* picks the best one on your PC.
- **Correct colour tags**: proxies keep the source's colour information; untagged SDR footage is tagged BT.709, so players show the same colours as the original.
- **Fast temporary folder**: encodes can go to an SSD first, so a slow archive disk only has to read.
- **Live progress, history and compare**: shows speed and time left while it works, keeps a record of every run with sizes before and after, and compares the same frame from the original and the proxy (wipe or side by side, up to 4:1).

## Install

1. Download the latest `Squeezy-<version>.zip` from [Releases](https://github.com/FabioACSantos/Squeezy/releases/latest) and extract it.
2. Double-click **Install.cmd**. No administrator rights are needed.
   - If ffmpeg is missing, the installer installs it with winget (`Gyan.FFmpeg`) and links it to Squeezy.
   - It shows which encoder Squeezy will use on your PC.
   - It adds Squeezy to the Start menu and the desktop.
3. Open **Squeezy**. It runs in your browser from a small local server on `127.0.0.1` that only your PC can reach, and it stops by itself when you close the tab. A conversion that is running keeps going after you close the tab.

To remove it, use *Settings › Apps › Squeezy* or run `Uninstall.cmd`. Your videos, proxies and `DLT` folders are never touched.

## Requirements

- Windows 10 or 11, with Windows PowerShell 5.1 (built in)
- ffmpeg (installed automatically when winget is available)
- For hardware encoding: an AMD, NVIDIA or Intel GPU with HEVC encoding. Without one, Squeezy uses software encoding.

## Safety

- Originals are never deleted automatically. With *Delete originals* they first move to `DLT`, and you delete them yourself from History, folder by folder, after a two-step confirmation.
- The local server accepts calls only from its own page, with a random key for each session.

## Licence

[MIT](LICENSE): free for anyone to use, at no cost.
