# Squeezy

Squeezy is a Windows app for archiving finished video footage. It finds folders whose clips are still at camera bitrates, converts them into high-quality HEVC proxies with ffmpeg on an AMD GPU, checks every proxy, and only then lets the originals go.

> Status: in development. Not released yet. The installer, documentation and releases will appear here.

## What it does

- **Audit**: scans your project folders and reads only the first and last clip of each one, so even large archives are checked quickly. Folders are grouped into "needs conversion", "maybe" and "already archived".
- **Convert**: encodes every clip of the chosen folders to HEVC (10-bit kept, resolution kept or capped at 4K / 1080p), with a bitrate that follows the picture size and never exceeds a share of the original's bitrate.
- **Verify before touching originals**: each proxy is checked (it exists, is not empty and has the same duration) before anything is moved.
- **Your choice for originals**: move them to a `DLT` folder and delete them later, after reviewing, or keep them in place with the proxies in a `proxies` subfolder.
- **Fast temporary folder**: encodes go to an SSD first, so a slow archive disk only has to read.
- **Live progress, history and compare**: live speed and ETA, a history of every run with sizes before and after, and a side-by-side / wipe comparison of the same frame from the original and the proxy.
- English and Portuguese.

## Requirements (planned)

- Windows 10 or 11
- An AMD Radeon GPU with HEVC encoding (`hevc_amf`)
- ffmpeg

## Licence

To be decided.
