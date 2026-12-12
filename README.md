<p align="center"><img src="assets/squeezy-icon.svg" width="112" alt="Squeezy"></p>

# Squeezy

Squeezy is a free Windows app for archiving finished video footage. It finds folders whose clips are still at camera bitrates, converts them into high-quality HEVC proxies with ffmpeg, checks every proxy, and only then lets the originals go.

**[Download Squeezy](https://github.com/FabioACSantos/Squeezy/releases/latest)** (latest: 1.2) · [User guide](docs/user-guide.md) · English and Portuguese

## What it does

- **Audit**: scans your project folders and reads every clip, four at a time. Clips it has already read are remembered, so later audits only read what is new or changed. Folders are grouped into *needs conversion*, *maybe* and *already archived*, each with a count of heavy, in-between and light clips, and a filter hides recent jobs.
- **Convert**: encodes the clips of the folders you pick to HEVC, in *Best* or *Compact* (about half the size) quality. 10-bit is kept, and the resolution is either kept or capped at 4K or 1080p. The bitrate follows the picture size and never exceeds a share of the original's bitrate.
- **Leaves alone what is already small**: light clips, clips already at an efficient bitrate for their resolution (for example converted before, with no `_Archive_` name), and clips whose proxy would not be at least 20% smaller stay as they are and never go to `DLT`.
- **Verify before touching originals**: each proxy must exist, not be empty and have the same duration before anything moves.
- **Your choice for originals**: move them to a `DLT` folder and, after reviewing, delete them from History (one folder or several at once), or put them back and drop the proxies with *Keep originals*. You can also keep them where they are from the start, with the proxies in a `proxies` subfolder.
- **Hardware or software encoding**: AMD (`hevc_amf`), NVIDIA (`hevc_nvenc`), Intel (`hevc_qsv`) or software (`libx265`, any PC, slower). *Automatic* picks the best one on your PC.
- **Correct colour tags**: proxies keep the source's colour information; untagged SDR footage is tagged BT.709, so players show the same colours as the original.
- **Fast temporary folder**: encodes can go to an SSD first, so a slow archive disk only has to read.
- **Live progress, history and compare**: shows speed, time left and when the whole queue should be done while it works, keeps a record of every run with sizes before and after, and compares the same frame from the original and the proxy (wipe or side by side, up to 4:1).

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

- Originals are never deleted automatically. With *Delete originals* they first move to `DLT`, and you delete them yourself from History or Compare, after a two-step confirmation. Only the files that run verified and moved are deleted.
- *Keep originals* puts each original back and checks it before its proxy is deleted.
- The local server accepts calls only from its own page, with a random key for each session.

## Licence

[MIT](LICENSE): free for anyone to use, at no cost.
