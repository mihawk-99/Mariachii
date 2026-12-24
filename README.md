<h1 align="center">
  <img src="docs/artwork/mariachii.webp" width="100%" alt="Mariachii">
</h1>

<p align="center">
  <a href="#getting-started"><img src="docs/artwork/badges/platform.svg" alt="Platform — Windows and Linux"></a>
  <a href="#architecture"><img src="docs/artwork/badges/graphics.svg" alt="Graphics — Vulkan 1.3"></a>
  <a href="#architecture"><img src="docs/artwork/badges/emulation.svg" alt="High-level emulation (HLE)"></a>
  <a href="LICENSE"><img src="docs/artwork/badges/license.svg" alt="License — GNU GPL v3"></a>
</p>

<p align="center">
  <strong>Open-source Switch 2 emulation for Windows and Linux</strong><br>
  Created by <a href="https://github.com/mihawk-99">mihawk-99</a> &nbsp;·&nbsp; <a href="https://x.com/Mihawk9_9">@Mihawk9_9 on X</a>
</p>

<p align="center">
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#compatibility">Compatibility</a> &nbsp;·&nbsp;
  <a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#library-and-controls">Library and controls</a> &nbsp;·&nbsp;
  <a href="#contributing">Contributing</a> &nbsp;·&nbsp;
  <a href="#license-and-third-party-terms">License</a>
</p>

<p align="center">
  <img src="docs/artwork/important-warning.svg" width="100%" alt="Important warning about piracy and permitted software">
</p>

## Mariachii is an independent open-source project, not a piracy project.

- **Piracy is not condoned.**
- **Use only software you’re authorized to run and copy.** This includes any updates, add-ons and local copies needed during play. An unencrypted file alone tells you nothing about those permissions.
- **No commercial games or guest system files are bundled.** Mariachii uses high-level emulation (HLE) to provide the system services that software calls. You don’t need a guest console firmware dump, guest BIOS or game decryption keys.
- **No game decryption.** Mariachii does not import game decryption keys, decrypt encrypted game packages or provide tools to bypass their copy protection.
- **Keep unauthorized copies and links out of this project.** Don’t request or share proprietary games, firmware, keys or instructions for bypassing access controls anywhere in this project.

---

Mariachii is an independent NX2 emulator for **Windows and Linux** (the PC version of [PS5_Mariachii](https://github.com/mihawk-99/PS5_Mariachii)). It runs supported, unencrypted Switch 2 software natively on x86-64 PCs with Vulkan 1.3, controller and keyboard/mouse input, audio and per-game saves. Once installed, you can play offline.

**We built the core runtime from the ground up.** Originally engineered in [PS5_Mariachii](https://github.com/mihawk-99/PS5_Mariachii) and brought to **Windows and Linux**, Mariachii has its own CPU translator, kernel, memory manager and parallel renderer. It integrates open-source code from PS5_Lichii, Eden and the yuzu Emulator Project, including the shader compiler, texture helpers and graphics definitions.

## Architecture

Mariachii translates the game’s ARM64 instructions to x86-64 for Windows and Linux processors. Its graphics engine groups drawing commands into batches that four workers can prepare in parallel. The engine preserves the order the game expects and can start reading the next frame’s commands while the workers finish the current one.

<a href="docs/artwork/architecture.svg">
  <img src="docs/artwork/architecture.svg" width="100%" alt="Mariachii architecture. The loader starts the game. The CPU and kernel run it using guest memory. The renderer decodes graphics commands, records work in parallel and submits the frame through Vulkan on Windows and Linux.">
</a>

<p align="center">
  <a href="docs/artwork/architecture.svg">Full-size diagram</a>
</p>

## Compatibility

**Mariachii is experimental.** Some programs run well, while others have rendering errors, freeze during area changes or fail to start. Performance varies by software, scene, GPU driver and hardware across **Windows and Linux**.

Sustained 60 FPS remains a goal. Current priorities include expanding game compatibility, loading textures on time, reducing stutter during area changes and preventing memory exhaustion in long sessions.

## Getting started

You’ll need a 64-bit **Windows** or **Linux** PC with a Vulkan 1.3–capable GPU and up-to-date graphics drivers. Check the terms that apply to your system and software.

**The first time each player opens Home**, choose whether to continue with automatic metadata/artwork downloads or use Home offline for everyone.

1. **Install or build Mariachii.** Download a Windows or Linux release build once available, or build from source.
2. **Add your software.** Place `.nro` homebrew applications or supported unencrypted `.nup` packages in your configured ROMs folder. Packages can combine base files, updates and additional content automatically. Mariachii cannot verify purchases or grant access rights.
3. **Launch a title.** Open Mariachii, choose **Refresh library** if needed, and select a title. Use the Quick Menu during gameplay to adjust settings or return to the library.

**Saves** are stored locally per player profile. Back up each player’s saves before testing a new build.

## Library and controls

- **Mariachii GameDB.** The library reads each game’s internal information and uses its application ID to look up missing titles. Choose from 32 interface languages in **Settings → Interface Language**. Menus follow your choice, including right-to-left navigation in Arabic. Library titles use it when available.
- **Game language.** Each player can choose from 18 options under **Settings → System/Game Language**. The preference takes effect the next time a supported game starts. Games with their own language settings may override it.
- **Controllers.** Inspect connected controllers, test sticks and triggers, and remap buttons under **Settings → Controllers**. Remapping changes gameplay controls while menu navigation stays the same.
- **Display.** Adjust VSync under **Graphics & Display**. The **Performance Overlay** shows frame rate, current resolution and live shader compilation in Full mode. You can simplify it or turn it off in Settings.

### Downloads and offline play

You can browse and play offline. **Settings → Graphics & Display → Offline mode** pauses name, artwork and event downloads for all players. The built-in catalog and previously saved content remain available. You can also place an empty `offline.mode` file in the Mariachii data directory before startup.

- **Download names & artwork** is on by default. Mariachii looks up missing names on Switchbrew and downloads metadata, logos and backgrounds from LaunchBox. You can turn this off for each player in **Settings → Graphics & Display**.
- **Download events** is on by default. Home checks GitHub Pages for updates. You can turn this off separately in the same menu.

These services can see your IP address and the files requested. Image requests can identify games you haven’t played. Home matches catalogs locally and does not upload your saves, library file or paths. **Clear artwork cache** in the same menu removes downloaded names and artwork for all players. To keep the cache from refilling, turn on Offline mode first.

## Contributing

Mariachii accepts contributions through [pull requests](https://github.com/mihawk-99/Mariachii/pulls) only. GitHub Issues are disabled.

Describe what changed and how you tested it. For performance improvements, include your operating system (Windows or Linux), CPU/GPU, graphics driver version and before-and-after measurements. Keep game files and private saves out of pull requests.

For code or artwork from another project, link the original version, explain what you changed and include its license and credits. Share only material you have permission to contribute and redistribute.

## License and third-party terms

Mariachii is free software under the [GNU General Public License, version 3](LICENSE), provided without warranty to the extent permitted by law. You may modify and redistribute it under those terms. Individual files, third-party software and assets retain their own notices and licenses.

**Mariachii uses code from [FFmpeg](https://ffmpeg.org/) under the GNU LGPL version 2.1 or later.** Downloading content gives you no additional rights to publish it. For attribution or rights concerns, [contact Mihawk](https://x.com/Mihawk9_9) with the file name, version and relevant details.

All trademarks belong to their respective owners. Mariachii is independent of Nintendo and Sony Interactive Entertainment. Neither company sponsors or endorses the project.

This product includes software developed by the University of California, Berkeley and its contributors. This product includes software developed by the NetBSD Foundation, Inc. and its contributors. This product includes software developed by Chris Provenzano. This product includes software developed by HD Associates, Inc and Jukka Antero Ukkonen.

<p align="center"><img src="docs/artwork/tram-line.svg" width="100%" alt=""></p>

<p align="center">
  <a href="https://github.com/mihawk-99/PS5_Mariachii">PS5 Version</a> &nbsp;·&nbsp;
  <a href="https://github.com/mihawk-99">GitHub</a> &nbsp;·&nbsp;
  <a href="https://x.com/Mihawk9_9">X</a> &nbsp;·&nbsp;
  <a href="LICENSE">GNU GPL v3</a>
</p>
