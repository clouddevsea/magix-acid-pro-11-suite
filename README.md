<h1 align="center">Magix Acid Pro 11 Suite - Loop-Based Music Production for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2ea44f?style=flat" alt="Release 2026"></p>

<p align="center"><i>Magix Acid Pro 11 Suite - multitrack recording, beatmapping, loop library, MIDI sequencing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Acid Pro 11 Suite on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Install Wizard for Windows</h2>

<p align="center">
  <a href="https://clouddevsea.github.io/magix-acid-pro-11-suite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added elastic audio stretching to the Clip Properties panel for WAV and AIFF files, with automatic transient detection.
* Fixed a crash when dragging Acid WAV loops into a project whose tempo map contains more than 200 markers.
* Improved multitrack recording stability on USB audio interfaces with buffer sizes below 128 samples.
* Removed the legacy DirectX instrument wrapper, so older DX plug-ins now load through the VST bridge only.
* Added automatic project backup to `Documents\MAGIX\ACID Pro\Backups` every ten minutes during playback.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 11.4.2 | 2026-02-11 | Elastic audio for WAV/AIFF, backup snapshots, DX wrapper removed |
| 11.4.1 | 2026-01-20 | Tempo map crash fix, VST3 scan speed, loop browser filters |
| 11.4.0 | 2025-12-09 | Beatmapper grid editor, MIDI capture, 64-bit rendering |
| 11.3.3 | 2025-11-04 | ASIO device hot-swap, meter scaling, project load timing |
| 11.3.2 | 2025-10-15 | Loop library index rebuild, mixer undo, export presets |

## Core features

* Records and edits unlimited audio and MIDI tracks in a single timeline.
* Beatmaps imported loops and one-shots to project tempo automatically.
* Ships with a bundled loop library indexed by tempo, key and genre tag.
* Supports Acid WAV, WAV, AIFF, MP3, OGG and FLAC on import.
* Provides a MIDI editor with velocity lanes and quantize-to-grid options.
* Renders mixes to WAV, AIFF, MP3 and FLAC with per-track stem export.
* Hosts VST2 and VST3 instruments and effects with sidechain routing.
* Includes a mixer with per-track EQ, sends and automation envelopes.

## Migration from previous versions

Projects saved in Acid Pro 10 open in version 11 with their tempo maps intact, but the DirectX effect slot is gone and any DX plug-in on an insert is bypassed until you replace it with a VST equivalent. Settings moved from the shared MAGIX folder to a per-version profile under `AppData\Roaming\MAGIX\ACID Pro\11.0`, so custom keyboard mappings and mixer templates do not carry over on their own.

Before upgrading, copy your old `ACID Pro\10.0` profile folder and any project folders to a separate drive. Install version 11, then use File > Import Legacy Settings to pull over keyboard shortcuts and template files from the backup; open each project once and re-save it to convert the DX slots.

## FAQ
​
### Do Acid WAV files created in earlier versions still beatmap correctly?
Yes. The beatmap engine reads the embedded tempo and root-note chunks the same way it did before, and the new grid editor lets you correct any marker placement the older files stored incorrectly.

### Can I keep running version 10 alongside version 11?
Yes, both install into separate program folders and keep separate profiles. Install version 11 first, then point any file associations back to the older build from the Windows Default Apps page if you need the older project format.
​
### Where did the DirectX plug-in entries go from my track inserts?
They are disabled, not deleted. Open the insert slot and the bypassed DX entry is listed with a warning icon; replace it with a VST version or remove it to clear the warning from the mixer strip.

### How does the ten-minute backup snapshot affect long recording sessions?
Snapshots are written to the project's backup folder while playback or recording is running and are capped at ten files, with the oldest rotated out. Disable the interval in Preferences > Folders if the extra disk writes matter for your drive.

## Notes

Magix Acid Pro 11 Suite is a product of MAGIX Software GmbH. MAGIX, ACID and Acid Pro are trademarks of MAGIX Software GmbH. VST is a trademark of Steinberg Media Technologies GmbH. Windows is a trademark of Microsoft Corporation. All other trademarks belong to their respective owners.

<!-- m:8008160d34 -->

