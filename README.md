<h1 align="center">Cyberlink Powerdirector 365 - Subscription Video Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Cyberlink Powerdirector 365 - timeline video editor, AI cutting tools, color grading, 4K export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cyberlink Powerdirector 365 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install in One Click</h2>

<p align="center">
  <a href="https://latasanchez.github.io/cyberlink-powerdirector-365/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added AI Auto Cut that detects silent gaps and redundant takes on the timeline and trims them into a review stack.
* Improved timeline scrubbing and proxy playback for 4K HEVC footage, reducing dropped frames during multi-track edits.
* Fixed an export stall that occurred when hardware encoding was selected on Intel Arc GPUs and the project contained nested sequences.
* Added native import for ProRes 422 LT and DNxHR LB clips without a transcode step.
* Removed the legacy 32-bit effects installer from the update package, so effects now ship as a single signed bundle.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-18 | AI Auto Cut, ProRes 422 LT import, Arc encode fix |
| 2026.1 | 2026-01-22 | Proxy playback rework, waveform sync, effects bundle |
| 2025.4 | 2025-11-11 | Multicam switching, color match, HEVC export presets |
| 2025.3 | 2025-09-16 | LUT manager, title templates, audio ducking |
| 2025.2 | 2025-07-08 | 10-bit timeline, viewer zoom, crash reporting |

## Core features

* Edit on a multi-track timeline with magnetic snapping, ripple delete, and nested sequence support.
* Use AI-assisted tools for scene detection, object tracking masks, and auto reframing from landscape to vertical.
* Grade color with scopes, white balance eyedropper, and importable .cube LUTs in a dedicated panel.
* Apply transitions, titles, and motion graphics from an in-app library that updates with the subscription.
* Match audio levels with automatic ducking and record voice-over directly to the timeline.
* Export to MP4 H.264, HEVC, AV1, and ProRes, with hardware encoding across NVIDIA, AMD, and Intel GPUs.
* Save and reuse project presets, effect stacks, and export profiles per destination format.
​
## Migration from previous versions

Projects saved in 2025.x open directly in 2026.2 and keep their timeline edits, transitions, and effect settings. The effects library moved from the shared ProgramData location to a per-user folder, so third-party effects installed manually under the old path must be reinstalled. The legacy 32-bit effects installer is retired, and two bundled title packs were discontinued in favor of their current replacements.

Before upgrading, open Preferences, then Project Backup, and export your custom presets and export profiles to a folder outside the application directory. After installing 2026.2, use Import Presets in the same panel to bring them back, then reopen each active project once to verify media relinking and effect substitution.

## FAQ

### Do projects from 2025.x need to be converted?

No. They open in 2026.2 with edits intact, and the first save writes in the current project format. Once saved, the file will not open in 2025.x again, so keep a copy if you still need an older build.
​
### Where did my custom LUTs go after the update?
​
The LUT folder moved to the per-user document path under PowerDirector 365 inside your Windows Documents directory. Copy your .cube files there, or point the LUT manager at your existing folder.

### Can I keep using the subscription on two PCs?

The subscription is tied to one account and can be active on two Windows machines at a time. Signing out of the application releases one seat for use elsewhere.

### What happens to my effects when the subscription lapses?

Projects remain editable and exportable. Subscription content such as premium effects, title packs, and stock assets stays visible on the timeline but is skipped during export.

## Notes

PowerDirector is a trademark of CyberLink Corp. This page summarizes release information for the Windows subscription edition and is not published by or affiliated with CyberLink Corp.

<!-- m:65f491ba91 -->

