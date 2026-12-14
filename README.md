<div align="center">

# YHG Assets Handler

**High-performance desktop utility for inspecting, extracting, and modifying Unity AssetBundles and serialized assets.**

[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows)](https://www.microsoft.com/windows)
[![Architecture](https://img.shields.io/badge/Architecture-x64-555555?style=for-the-badge)](#system-requirements)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg?style=for-the-badge)](License.txt)

<br>

```
Inspect  •  Extract  •  Edit  •  Replace
```

A dedicated native workspace engineered for Unity `.assets` files and AssetBundle archives.

<br>

[![Download](https://img.shields.io/badge/Download-Latest_Release_(x64)-2563EB?style=for-the-badge&logo=windows)](https://github.com/yhgindian/yhg-assets-handler/releases/latest)

<br>

[**Releases Archive**](https://github.com/yhgindian/yhg-assets-handler/releases)
&nbsp; • &nbsp;
[**Issue Tracker**](https://github.com/yhgindian/yhg-assets-handler/issues)
&nbsp; • &nbsp;
[**Tools Portal**](https://tools.yhgindian.com)

</div>

---

## Overview

**YHG Assets Handler** is a Windows tool for working with Unity assets files and bundle files. With it you can:

- Open Unity AssetBundles and `.assets` files and browse everything inside them
- Search and filter assets, and inspect their details
- Extract assets, singly or in batches
- Edit assets and replace them with your own files
- Export and import textures
- Export and import 3D meshes (OBJ, FBX, glTF / GLB, DAE)
- Export and import audio (WAV, MP3, OGG)
- Import fonts and text assets
- Save your changes back to the file or bundle

> **Not affiliated with Unity.** YHG Assets Handler handles Unity assets files and bundle files. It is not an official Unity product and is not affiliated with, endorsed by or sponsored by Unity Technologies. "Unity" is a trademark of Unity Technologies.

---

## Core Capabilities

<table>
<tr>
<td width="50%" valign="top">

### 📦 AssetBundle Support
Inspect compressed and uncompressed Unity AssetBundles with instant directory breakdown and recursive hierarchy navigation.

</td>
<td width="50%" valign="top">

### 🗂️ Serialized Asset Support
Directly inspect, read, and deserialize raw `.assets` and resource container structures.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 Advanced Asset Explorer
Instant indexing, multi-rule filtering, and search engine for deep asset graph discovery.

</td>
<td width="50%" valign="top">

### 📤 High-Speed Asset Extraction
Batch or selective extraction of binary objects, text assets, scripts, and media streams.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ✏️ In-Place Asset Replacement
Direct binary substitution for supported object types with automatic pointer re-indexing.

</td>
<td width="50%" valign="top">

### 🖼️ Texture2D Pipeline
Lossless PNG exporting and importing pipeline for direct runtime texture modifications and replacements.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧊 3D Mesh Import & Export
Export and import meshes as OBJ, FBX, glTF / GLB and DAE (PLY and STL import too), with live progress.

</td>
<td width="50%" valign="top">

### 🔊 Audio Import & Export
Export AudioClips to WAV, OGG or MP3, and import WAV, MP3 or OGG files back into assets and bundles.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### ⚙️ Deep Metadata Inspection
Read typetrees, class IDs, memory offsets, and container headers directly without external dependencies.

</td>
</tr>
</table>

---

## Plugins

- **Plugin Manager** (`Tools > Plugin Manager...`): see which plugins are loaded and their status.
- Installed plugins and their credits are listed in `App > About`.

---

## Downloads & Distribution

YHG Assets Handler ships as a single self-contained **Windows x64** build. No .NET runtime is required.

<div align="center">

[![Download](https://img.shields.io/badge/Download-Latest_Release_(x64)-2563EB?style=for-the-badge&logo=windows)](https://github.com/yhgindian/yhg-assets-handler/releases/latest)

[**View All Release Tags & Changelogs →**](https://github.com/yhgindian/yhg-assets-handler/releases)

</div>

---

## System Requirements

| Parameter | Minimum Requirement | Recommended Specification |
|---|---|---|
| **OS** | Windows 10 x64 (Build 1909+) | Windows 11 x64 |
| **Processor** | Intel Core i3 / AMD Ryzen 3 (64-bit) | Quad-Core Intel Core i5 / AMD Ryzen 5 or better |
| **Memory** | 4 GB RAM | 8 GB+ RAM (For large bundle indexing) |
| **Storage** | 200 MB free space | NVMe SSD for fast large-file I/O |
| **Display** | 1280 x 720 | 1920 x 1080 or higher (DPI-aware) |
| **Runtime** | None needed (self-contained) | None needed |

---

## Third-Party Libraries & Credits

YHG Assets Handler uses these libraries and components:

| Library / Engine | Purpose | License |
|---|---|---|
| **AssetsTools.NET** | Unity serialized file & asset bundle engine | MIT |
| **AssetRipper.TextureDecoder** | Texture format decoding | MIT |
| **Mono.Cecil** | Assembly reading | MIT |
| **Autodesk FBX SDK** | FBX, OBJ and DAE import / export (statically linked) | Autodesk FBX SDK license |
| **AssimpNet / Assimp** | glTF / GLB, PLY and STL mesh import | MIT / BSD-3-Clause |
| **Fmod5Sharp** | FSB5 sound bank reading | MIT |
| **NAudio.Core, OggVorbisEncoder, IndexRange** | Audio decoding / encoding (Fmod5Sharp dependencies) | MIT |
| **NLayer, NVorbis** | MP3 and OGG decoding for audio import | MIT |
| **StbImageSharp / StbImageWriteSharp** | Image loading and writing | Unlicense / MIT |
| **Newtonsoft.Json** | JSON | MIT |
| **CommunityToolkit.Mvvm** | MVVM primitives | MIT |
| **SkiaSharp** | 2D rendering | MIT |
| **YHG.FastBF** | Fast binary file helpers ([source](https://github.com/yhgindian/YHG.FastBF)) | MIT |
| **PVRTexLib** | PowerVR texture compression | Imagination license |
| **crunch / crnlib** | Crunch texture compression | zlib |
| **ISPC Texture Compressor** | BC / ASTC texture compression | MIT |
| **bcdec** | BC1–BC7 texture decompression | MIT / Unlicense |
| **Sutrayan UI** | User interface framework | Proprietary (private source) |

The complete list with authors and license texts is in [License.txt](License.txt) and in `App > About`. Third-party components remain subject to their own licenses.

This product includes the Autodesk® FBX® SDK; see [License.txt](License.txt) for the required notice.

---

## Support

If you find YHG Assets Handler useful for your workflow, consider supporting development:

<div align="center">

### Support via UPI
`yellowhostgamingbs1@oksbi`

<br>

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Support_Development-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/yhgindian)

</div>

---

## License

**YHG Assets Handler** is proprietary software. Copyright (c) 2026 YHGIndian (Naveen Ojha). All rights reserved.

The source code is private. You may use the application, but you may not modify it, create derivative works, or decompile / reverse-engineer it except where the law allows. See [License.txt](License.txt) for the full terms.

Third-party components remain governed by their own licenses (see above and in [License.txt](License.txt)).

---

<div align="center">

**YHG Assets Handler** • Developed by [yhgindian](https://github.com/yhgindian)

[Official Releases](https://github.com/yhgindian/yhg-assets-handler/releases) • [YHG Tools](https://tools.yhgindian.com)

</div>