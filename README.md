# Americas Launcher Runners

Runner catalog for **Americas Launcher v3.6.2**: source links, GPU recommendations and the `runners.json` profile file the launcher loads from disk.

<p align="center">
  <a href="https://uplora.link/americas_launcher"><b>⬇️ Download Americas Launcher v3.6.2</b></a> ·
  <a href="https://github.com/americas-launcher-win64/americas-launcher">Project page</a> ·
  <a href="https://github.com/americas-launcher-win64/americas-launcher-docs">Documentation</a> ·
  <a href="https://github.com/americas-launcher-win64/americas-launcher-releases">Releases</a>
</p>

<p align="center"><img src="https://pichostttt.top/americas-launcher-gta6-2.jpg" width="900" alt="Americas Launcher — Larp Based Runners"></p>

## What a runner is

A runner is a GTA VI compatibility layer. Americas Launcher downloads its source or release, installs the required build tools with winget, builds it if needed and launches it with your own unpacked game files. **One launcher window has one card per runner**, so a runner selected from **Home** or from a page reaches the same state.

## Built-in runners

| ID | Runner | Source | Short notes |
|---|---|---|---|
| `vodka` | **Vodka** | `git.gtahub.st/github/git.vodka.build--skuza--vodka` | Direct3D 12 layer by skuza; project stopped at **0.9.2** |
| `vodka-rdna` | **Vodka-RDNA** | `git.gtahub.st/VGLALALA/vodka-rdna` | AMD RDNA build of Vodka, built from source |
| `vodka-continued` | **Vodka Continued** | `git.gtahub.st/ClemEsBot1/vodka-continued` | Community continuation; stream budget and VRAM limit settings |
| `cnf-community` | **Larpcity (Community)** | `github.com/larpcity/larp` | LARP runner with FULL / UPDATE zips and in-launcher Game Settings |
| `cnf-amd` | **Larp-AMD** | `github.com/iceboerg00/larp-amd` | LARP runner for AMD GPUs |
| `cnf-original` | **Original CNF** | `git.gtahub.st/recklessfish/CNF-Larp` | The original CNF build |
| `cnf-gimzzy` | **Gimzzy** | — | Gimzzy CNF-based runner |
| `lmb` | **Larp More Better (LMB)** | `github.com/larp-more-better/larp-more-better` | Windows x64 compatibility runtime; v0.9.0+ needs Native Setup once |
| `darner` | **Darner** | `git.gtahub.st/TrustNo1/Darner` | Old NVIDIA VIctory build with its own page and Runtime downloads |
| `foxhound` | **FoxHound** | `git.gtahub.st/github/readmet3xt-lab--foxhound` | Standalone runner with its own settings window |
| `revictory` | **ReVIctory** | `github.com/ReTerryDavis/ReVIctory` | Rebuilt VIctory runner |
| `sandbar` | **VIctory - SandBar** | `github.com/SandBar-developer/VIctory-SandBar` | SandBar's VIctory fork |
| `victory-bogdy` | **VIctory - Bogdy** | `git.victorybogdy.com/victory-bogdy/victory-bogdy` | AMD-tuned VIctory fork |
| `coroq` | **Coroq** | `git.gtahub.st/InternalEXE/coroq` | By InternalEXE; starts the game directly; 7-page Game Settings |
| `tequila` | **Tequila** | `github.com/recompdev/tequila` | By recompdev; runs `launch.exe` |
| `minixs` | **MiniXS** | — | Lightweight runner by Androtim |
| `kovak` | **Project-Kovak** | — | Solution runner for GTA VI on PC |
| `custom` / `custom2` / `custom3` | **Custom Runner 1–3** | your GitHub repository | Must build like a VIctory fork: `cargo build --release` → `target\release\victory.exe` |

IDs are stable and used in settings, shortcuts and `--play <runner>`.

## Recommended runners

| Graphics card | Runners |
|---|---|
| **NVIDIA** | Vodka, Larpcity (Community), Original CNF |
| **AMD** | Larpcity (Community), Larp-AMD, ReVIctory |

The **Home** page lists the recommended runners for the GPU you choose on the Launch page.

## Pages in the launcher

| Page | Runners |
|---|---|
| **Launch** | runner cards such as **FoxHound** and **ReVIctory** |
| **Larp Based Runners** | **Larpcity (Community)**, **Larp-AMD**, **Original CNF**, **Vodka** and **Gimzzy** with steps and log per card |
| **Darner** | **Darner** with **Install last**, **Install old**, **Check for updates**, **Play with Framegen** and **Runtime** buttons |
| **Launch Game** | **Coroq**, **Tequila**, **MiniXS** and other one-click runners |

## How runners are set up

1. The launcher fetches build tools with winget: Git, Visual Studio Build Tools for C++, Rust and, for some runners, PowerShell 7.
2. It downloads the runner source or the release package.
3. It builds the runner if the runner uses a source build (`cargo build --release`).
4. It starts the runner with your **Game Folder** and **Game Executable** from **Settings → Game**.
5. Existing files in the runner's `data` and `mods` folders are preserved across installs and updates.

## `runners.json`

`runners.json` is the profile file the launcher loads from disk. It carries Git repositories, build commands, executables and notes for profiles such as Darner, VIctory - SandBar, VIctory - Bogdy, Vodka, Vodka-RDNA, Vodka Continued and the three custom slots. Other built-ins are compiled into the launcher.

The file can contain user edits. A hand-added Git profile uses the launcher's fallback definition; the three custom slots also support installing a release.

## Docs

Full guide: [americas-launcher-win64/americas-launcher-docs](https://github.com/americas-launcher-win64/americas-launcher-docs) — see `runners.md` for the long version and `shortcuts.md` for `--play <runner>`.
