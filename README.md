<h1 align="center">Topaz Studio 2 - AI photo editing and creative effects for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Topaz Studio 2 - RAW photo editor, AI adjustments, creative effects, Windows image editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Topaz Studio 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">PowerShell Setup Button</h2>

<p align="center">
  <a href="https://chetanyilmaz77.github.io/topaz-studio-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a batch processing queue that applies saved Looks to multiple RAW and TIFF files from the File menu.
* Fixed a crash when opening Nikon NEF files with embedded sidecar XMP metadata on systems with non-ASCII user paths.
* Improved GPU acceleration for the Adjustments panel, cutting preview render time on 4K images by roughly 30 percent.
* Removed the legacy 32-bit installer and the deprecated JPEG 2000 export option.
* Updated the bundled camera profile database to include recent mirrorless bodies and lens correction data.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.9.4 | 2025-11-18 | Batch processing queue, GPU preview speedup, NEF crash fix |
| 2.9.3 | 2025-09-02 | Updated camera profiles, mask feathering fix, UI scaling |
| 2.9.2 | 2025-07-14 | New Looks pack, TIFF export fix, histogram accuracy |
| 2.9.1 | 2025-05-27 | Plugin host stability, color space handling, startup speed |
| 2.9.0 | 2025-04-08 | Reworked Adjustments panel, preset import, DNG support |

## Core features

* Apply AI-driven adjustments including denoise, sharpen, and clarity to RAW files.
* Stack and reorder creative effects through the Looks and Effects panels.
* Import and export custom presets as .ts2look files.
* Work with RAW, DNG, TIFF, JPEG, and PNG inputs.
* Use layer masks with brush, gradient, and color range selection.
* Host external plugins from the Filters menu.
* Export with configurable color space and bit depth settings.
* Preview edits non-destructively before committing to export.
​
## Migration from previous versions

Version 2.9 moves custom Looks from the per-user Documents folder to `%APPDATA%\Topaz Labs\Studio 2\Looks`, and the legacy 32-bit installer is no longer distributed. JPEG 2000 export has been removed, so existing JPEG 2000 workflows must switch to TIFF or PNG output. Presets saved with the old `.ts2` extension are read on first launch but converted to `.ts2look`.

Before upgrading, back up your Looks and presets by copying the old Documents folder to a safe location. After installing 2.9, open Preferences, then Presets, and use Import Presets to point at the backup. Confirm the converted entries appear in the Looks panel, then delete the backup once verified.

## FAQ

### Can I keep editing files I started in version 2.8?

Yes. Project files and sidecar metadata from 2.8 open in 2.9, and exported images retain their original color profiles. Only JPEG 2000 outputs are no longer produced.

### Why does the Adjustments panel preview look different after updating?

The 2.9.4 GPU pipeline renders previews at higher precision, so some highlights and shadows may appear slightly different from cached thumbnails. Regenerate thumbnails from the File menu to refresh them.

### How do I move my custom Looks to another Windows machine?

Copy the `Looks` folder from `%APPDATA%\Topaz Labs\Studio 2\` on the source machine and paste it into the same path on the target, then restart Topaz Studio 2.

### Does the batch queue support different Looks per file?

Yes. Add files to the queue, assign a Look to each entry in the queue list, and choose an output folder before starting the run.

## Notes

Topaz Studio 2 is a product of Topaz Labs. Windows is a trademark of Microsoft Corporation. Camera and lens names referenced in profile data remain the property of their respective manufacturers.

<!-- m:9b19bfaf07 -->

