# Squeezy user guide

## 1. Audit

1. In **Audit**, paste the path of a root folder, for example `D:\Videos\Projects\2026`, and press **Add**. You can add several.
   Tip: in Explorer, Shift + right-click a folder and choose *Copy as path*.
2. Press **Analyse**. Squeezy reads every clip of every folder with videos (macOS `._` files are ignored):
   - a clip above **20 Mbps** makes the folder *Needs conversion* (picked by default)
   - clips up to **14 Mbps**, or already efficient for their resolution, count as *Already archived*
   - in between: *Maybe*

   The **Clips** column shows how many are heavy, in between and light, and each folder shows its heaviest and lightest clip. The first audit of a large archive takes a few minutes; Squeezy remembers what it read, so later audits only read new or changed clips. You can change both thresholds in Settings.
3. The time filter next to the folder count hides recent folders (default: the last 3 months), so jobs still in progress are left alone.
4. Folders you saw but did not pick, and folders converted with the originals kept, appear under **Previously skipped**.

## 2. Convert

1. Pick the folders and a preset:
   - **Keep resolution**: each clip keeps its resolution, and the bitrate follows the picture size.
   - **4K** or **1080p**: the short side is capped at 2160 or 1080 pixels.
2. Choose the archive quality: **Best**, or **Compact** for about half the size.
3. Choose what happens to the originals:
   - **Delete originals**: once every proxy is verified, the originals move to a `DLT` subfolder and the proxies take their place. You delete `DLT` later from History.
   - **Keep originals**: the originals stay where they are, and the proxies go into a `proxies` subfolder.
4. Press **Convert**. **Live** shows the current clip, speed, time left, **Done ≈** (when the whole queue should end, from the speed measured for each resolution) and the log.
   **Stop** is safe in phase 1: the originals have not been touched yet. Running the same folder again resumes where it stopped.

Proxies are named `<clip>_Archive_<4k|1080p|…>.mp4` and keep the original's dates, timecode, audio tracks and colour tags.

Some clips are left exactly as they are and never go to `DLT`: light clips, clips already at an efficient bitrate for their resolution, and clips whose proxy would not be at least 20% smaller. The folder log says why for each one.

## 3. Review and delete

- **History** opens on *To review*: runs whose originals are still in `DLT`. *All* shows every run. Click a row to open its folder in Explorer.
- **Compare** extracts the same frame from the original and the proxy, so you can check them at 1:1 or zoomed (wipe or side by side).
- When you are happy, press **Delete originals** on that folder (in History or Compare). Squeezy shows the exact files and asks twice. The files are deleted permanently, not sent to the Recycle Bin.
- To delete several folders at once, tick them (Shift + click ticks a range) and press **Delete originals of N folder(s)**.
- **Keep originals** does the opposite: it puts each original back where it was, checks it, then deletes its proxy. It can also hide the folder from future audits.
- A reminder appears when originals have waited in `DLT` for 14 days (you can change this in Settings).

## 4. Settings

| Setting | What it does |
|---|---|
| Language | English or Portuguese |
| ffmpeg | Folder with `ffmpeg.exe` and `ffprobe.exe`. Leave it empty to use the PATH. |
| Temporary folder | Where proxies are encoded before they are copied into the folder. Use a fast internal SSD. It is emptied after each folder, so it takes no space day to day. |
| Encoder | Automatic, AMD, NVIDIA, Intel or Software (libx265) |
| Encoder profile | Quality, Balanced or Speed |
| Clips at once | One (default) or two clips encoded at the same time. Two is forced back to one when the temporary folder is on the same disk as the footage. |
| Video quality | Bitrate and maximum for 4K and 1080p. Other sizes follow the picture area. |
| Cap by the original | The proxy never exceeds this % of the original's video bitrate (default 60%). |
| Skip light clips | Clips already at or below the *Already archived* threshold are left as they are. |
| Already efficient | Clips at or below this % of the bitrate for their resolution are left as they are (default 125%). |
| Worth it | The original is kept, and the proxy discarded, unless the proxy is at least this % smaller (default 20%). |
| Audio | AAC 192/256/320 kbps; AAC that is already light enough is copied. |
| Folders to skip, names, sidecars | Folder names the audit skips; names of the DLT, temporary and proxies folders; the proxy suffix; which sidecar files stay next to the proxy |

Settings are saved in `%LOCALAPPDATA%\Squeezy\settings.json`, together with the history.
