<h1 align="center">Otoy Octanerender Prime - GPU Photorealistic Renderer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Otoy Octanerender Prime - GPU rendering, path tracing, photorealistic animation, ORBX workflow</i></p>

<p align="center"><img src="./assets/cover.png" alt="Otoy Octanerender Prime on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Launch the Installer</h2>

<p align="center">
  <a href="https://pratamaanil.github.io/otoy-octanerender-prime/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added adaptive sampling to the Direct Lighting and Path Tracing kernels in the Render Settings dialog, with a per-kernel noise threshold slider.
* Improved denoising throughput on RTX 40 series cards, cutting final-frame denoise time roughly in half at 4K on multi-layer EXR output.
* Fixed a crash when reloading an ORBX scene that referenced missing VDB volume assets from a network path.
* Removed the legacy 32-bit import shim, so .abc and .fbx import now always routes through the current Alembic and FBX importer modules.
* Updated the bundled NVIDIA driver dependency to the 572.x branch for Octane Standalone and all pinned host plugins.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Adaptive sampling, faster denoise, VDB reload fix |
| 2026.1 | 2026-01-14 | Out-of-core texture streaming, ORBX relink dialog |
| 2025.4 | 2025-11-19 | Volumetric scatter improvements, EXR multilayer export |
| 2025.3 | 2025-09-24 | GPU memory profiler, hair and fur shading updates |
| 2025.2 | 2025-07-30 | Denoiser AOV fixes, Cinema 4D 2026 plugin support |

## Core features

* Renders photorealistic stills and animations on GPU via the Octane path tracing kernel.
* Opens and saves ORBX packages that bundle scene, materials, and render settings in one file.
* Supports up to eight GPUs in one session with per-GPU memory and load readouts in the Devices panel.
* Provides scatter, volume, hair, and Toon BSDF shading nodes editable from the Node Graph editor.
* Exports multilayer EXR, PNG, and 16-bit TIFF sequences with AOV and render pass channels.
* Streams out-of-core textures and volumes so scenes can exceed combined VRAM when disks allow.
* Pairs with Octane plugins for Cinema 4D, Blender, 3ds Max, Maya, and Unreal Engine.
* Offers live render preview in the Octane Standalone viewport with progressive and region render modes.

## Migration from previous versions

Version 2026.2 drops the 32-bit import shim and moves all Alembic and FBX handling to the current importer modules, so scenes that relied on legacy import flags will reimport with default smoothing and unit settings. User preferences, GPU device selections, and custom kernel presets now live under the 2026 folder in %APPDATA%\Otoy\Octane, and the old 2025 folder is read once for import, not updated. Saved node graphs and .ocs files remain compatible, but ORBX packages that referenced absolute network paths need relinking.

Before upgrading, open the Preferences dialog and export a backup of your kernel presets and device settings, then copy the 2025 folder in %APPDATA%\Otoy\Octane to a safe location. Run the 2026.2 installer, launch Octane Standalone, and confirm the import prompt pulls your prior presets and GPU selections across. Reopen your ORBX scenes once to relink any missing VDB or texture paths, then delete the backup only after your first successful render.

## FAQ

### Why does Octane list fewer GPUs than my machine has installed?

The Devices panel only enumerates GPUs that pass the compute capability check and are not reserved by another running render session or driver-level display capture. Close other Octane instances, then press Refresh in the Devices tab.

### Can Octane Standalone open a scene and then resave it for a plugin workflow?

Yes. Open the ORBX or .ocs in Standalone, adjust the kernel and material nodes as needed, and save. Plugin nodes appear as generic Octane materials until the matching plugin opens the file.

### What happens to my out-of-core texture cache between sessions?

The cache under %LOCALAPPDATA%\Otoy\Octane\cache persists between launches and is pruned automatically when it exceeds the size set in Preferences. Clear it manually from Preferences if you change texture asset locations.

### How do I confirm which render kernel produced an exported frame?
​
Each exported frame carries its kernel name and sampling settings in the EXR metadata, readable from the Image Info panel in Octane Standalone or from the file header in most compositors.

## Notes

OctaneRender and Otoy are trademarks of Otoy, Inc. This page documents the Windows build of OctaneRender Prime distributed for Windows 10 and Windows 11. NVIDIA, Cinema 4D, Blender, Maya, 3ds Max, and Unreal Engine are trademarks of their respective owners.

<!-- m:e66c4d02ca -->

