<p align="center">
  <img src="assets/branding/datura-logo-1024.png" width="160" alt="Datura 2.0: Moonbeam logo">
</p>

<h1 align="center">Datura</h1>

<p align="center">
  <strong>Stream your PC's games to your PS5 at up to 4K and 120 FPS — styled in Project Quicksilver obsidian and crimson.</strong>
</p>

<p align="center">
  <sub>Formerly Nightshade Stream · Title ID <code>PPSA99002</code></sub>
</p>

<p align="center">
  <a href="https://github.com/Oliv3rmoon/Datura/releases"><img src="https://img.shields.io/github/v/release/Oliv3rmoon/Datura?include_prereleases&style=for-the-badge&color=e82252&labelColor=12131b&label=PUBLIC%20BUILD" alt="Latest public build"></a>
  <a href="https://discord.gg/pSqgRU3YP9"><img src="https://img.shields.io/badge/NIGHTLY-DISCORD-924eff?style=for-the-badge&logo=discord&logoColor=white&labelColor=12131b" alt="Discord: join nightly"></a>
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><img src="https://img.shields.io/badge/NIGHTLY-INSIDER-e82252?style=for-the-badge&labelColor=12131b" alt="nightly insider"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-GPL--3.0-6b7280?style=for-the-badge&labelColor=12131b" alt="License: GPL-3.0-or-later"></a>
  <a href="https://buymeacoffee.com/oliv3rmoon"><img src="https://img.shields.io/badge/SUPPORT-BUY%20A%20COFFEE-e82252?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=12131b" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <a href="https://github.com/Oliv3rmoon/Datura/releases/latest"><strong>Download latest release (01.001.002)</strong></a> ·
  <a href="https://github.com/Oliv3rmoon/Datura/releases">All releases &amp; source archives</a> ·
  <a href="https://discord.gg/pSqgRU3YP9">Join nightly</a>
</p>

> [!IMPORTANT]
> **Project Quicksilver Public Rollout — Datura 2.0: Moonbeam (`PPSA99002`) is coming soon alongside Nightshade 2.**
> Datura 2.0 is in active development *(physical PS5 verification pending)* with a hardened PS5 self-updater, **NightMount 2.0** X-Ray & fan telemetry integration, the **Project Quicksilver Moonbeam** glass UI, **18 offline Living Seasons**, **DualSense battery % HUD**, shareable stream presets, enhanced pacing diagnostics, and **one-click redacted diagnostics export** — while keeping `/data/prosperolight` and all your saved PCs, pairings, and settings intact.
> **Current live build:** **[01.001.002](https://github.com/Oliv3rmoon/Datura/releases/tag/01.001.002)** stays live on GitHub Releases with `PPSA99002.zip`, `SHA256SUMS`, and its matching GPL Corresponding Source (`Datura-01.001.002-source.tar.gz`).

<p align="center"><sub>If Datura works for you, a ⭐ on GitHub helps other PS5 owners find it.</sub></p>

---

Datura is a native game-streaming client for the PS5, and a Nightshade app by **[Oliv3rmoon](https://github.com/Oliv3rmoon)**: run Sunshine on your PC, pair once, and play your games and your desktop on the console. The current published release is **[01.001.002](https://github.com/Oliv3rmoon/Datura/releases/tag/01.001.002)**; what changed is in the [changelog](CHANGELOG.md).

## Why Datura

- **Native PS5 video.** Hardware-decoded H.264 and HEVC, HDR10 included, at 1080p, 1440p or 4K, and at 30, 60, 90 or 120 FPS (or any rate from 30 to 120).
- **Smooth by design.** Frame pacing in three modes (Unpaced, Paced and Paced+VRR), and an optional PyroWave GPU decoder for hosts that support it.
- **Limits that were measured.** On one test setup, native 4K HEVC at 120 FPS stayed smooth up to 80 Mbps and froze above 100 Mbps. The [performance guide](docs/PERFORMANCE_GUIDE.md) has the numbers for each frame rate, and says where they stop applying.
- **Up to four DualSense controllers,** with haptics and adaptive triggers, plus a USB keyboard and mouse, an on-screen keyboard and a controller-driven mouse mode.
- **A launcher made for the couch.** Your PCs found on the network, several saved, with their application artwork, home-screen forwarders, a performance overlay and 31 languages.
- **Nightshade's look.** Black glass panels and a crimson accent today, upgrading to the sculpted **Project Quicksilver Moonbeam** glass look and icon in 2.0.
- **Updates from its own releases.** At startup Datura checks this repository for a newer release and installs it with **Update now**. Your PCs, pairing and settings carry over: it keeps the title ID (`PPSA99002`) and the data folder (`/data/prosperolight`).

## Install

You need a PS5 with a compatible homebrew environment and title loader already set up. Datura does not install or provide an exploit.

1. Close the app if it is running.
2. Download `PPSA99002.zip` from the [latest release](https://github.com/Oliv3rmoon/Datura/releases/latest) and unzip it.
3. Copy its `PPSA99002` folder over your current one (`/data/homebrew/PPSA99002`), replacing the files.

It keeps the original's title ID, so it installs over the original and your PCs, pairing and settings stay as they are. The home screen calls it **Datura**; the new icon and pictures show once the title is registered again (remove its old registration from the home screen and let your loader, such as NightMount / ShadowMountPlus, register it). To go back, copy an [official release](https://github.com/BlackBearRevived/ProsperoLight/releases) over it the same way. Don't leave a `PPSA99002.exfat` or `PPSA99002.ffpfsc` mounted beside the folder.

**Then:** start Sunshine, or a compatible host, on your PC (a wired network is strongly recommended). Open Datura, choose the PC it found or add its address, and enter the pairing PIN in the host's web interface. Open **Games** and choose an app or Desktop. Hold the touchpad down until it clicks and press **L1** to end the stream and return to the launcher. The [user guide](docs/USER_GUIDE.md) covers pairing, controllers, settings and saved data.

### Updates

Once per launch Datura asks GitHub for the newest release of [Oliv3rmoon/Datura](https://github.com/Oliv3rmoon/Datura/releases) that is not a pre-release. When it is newer than the one installed and carries `PPSA99002.zip` and `SHA256SUMS`, the app offers **Update now**, **What's new** and **Skip**; **Update now** downloads the ZIP, checks it against `SHA256SUMS`, and replaces the app's files once it has closed. Your data in `/data/prosperolight` is not touched. It needs a folder installation with filesystem access for this (the console's payload loader on port 9021); otherwise update by copying the folder as above. Complete matching GPL Corresponding Source archives ship alongside every binary release on [GitHub Releases](https://github.com/Oliv3rmoon/Datura/releases).

## Docs

| For | Start here |
| --- | --- |
| **Players** | [User guide](docs/USER_GUIDE.md) · [Performance guide](docs/PERFORMANCE_GUIDE.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) |
| **Advanced users** | [PyroWave](docs/PYROWAVE.md) · [DualSense](docs/DUALSENSE.md) · [Frame pacing tests](docs/PACING_TEST_MATRIX.md) · [Home-screen forwarders](docs/FORWARDER.md) |
| **Developers** | [Getting started](docs/GETTING_STARTED.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) · [Deployment](docs/DEPLOYMENT.md) |
| **Maintainers** | [Configuration](docs/CONFIGURATION.md) · [Validation](docs/VALIDATION.md) · [Release packaging](docs/RELEASE_ZIP.md) · [Contributing](CONTRIBUTING.md) |
| **Project** | [Changelog](CHANGELOG.md) · [Roadmap](docs/ROADMAP.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) |

## Requests, bugs and support

- **Ask for a fix or a feature:** [open an issue](https://github.com/Oliv3rmoon/Datura/issues/new/choose), or ask in **[nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
- **Bugs in my releases:** open an issue here. Turn on **Diagnostic logs** in Settings first; the About page shows where the logs are. Leave pairing PINs, host names and addresses out.
- **If my work helps you,** you can [buy me a coffee](https://buymeacoffee.com/oliv3rmoon).

## The Nightshade family

<p align="center">
  <img src="docs/images/quicksilver-family-rollout.jpg" width="100%" alt="Project Quicksilver — The Nightshade Family Rollout: all seven sculpted obsidian-glass PS5 homebrew apps">
</p>

All eight public repositories and **NightMount 2.0** by **[Oliv3rmoon](https://github.com/Oliv3rmoon)** are upgrading together under **Project Quicksilver** — one obsidian visual language, one Discord ([nightly](https://discord.gg/pSqgRU3YP9)):

| App | What it is | Title ID / Role |
| --- | --- | --- |
| [**Nightshade 2**](https://github.com/Oliv3rmoon/Nightshade) | Multi-system PS5 emulator hub (**Switch runs on PS5 today**; 31 systems in development, 2 planned). | `PPSA99008` |
| [**Dulcamara**](https://github.com/Oliv3rmoon/Dulcamara) | RPG Maker 2000/2003 & Ren'Py visual novel player — **Dulcamara 3.0: Nocturne** upcoming. | `PPSA75483` |
| [**Physalis**](https://github.com/Oliv3rmoon/Physalis) | Live TV, IPTV playlists, Xtream, MPEG-2, and Plex — **Physalis 2.0: Lantern** upcoming. | `PPSA99003` |
| **Datura** *(this repo)* | Moonlight PC-to-PS5 game streaming up to 4K 120 FPS — **Datura 2.0: Moonbeam** upcoming. | `PPSA99002` |
| [**Mandrake**](https://github.com/Oliv3rmoon/Mandrake) | PlayStation 1 emulation with SwanStation & Beetle PSX — **Mandrake 2.0: Sovereign** upcoming. | `PPSA98510` |
| [**Solanum**](https://github.com/Oliv3rmoon/Solanum) ([catalog](https://oliv3rmoon.github.io/Solanum-Catalog/)) | Open-source PS5 homebrew store backed by 154 SHA-256-pinned apps — **Solanum 1.0: Herbarium** upcoming. | `PPSA76526` |
| [**Petunia**](https://github.com/Oliv3rmoon/Petunia) | Native PS5 internet radio client powered by Radio Browser — **Petunia 1.0: Resonance** upcoming. | `PPSA99017` |
| [**Belladonna 2.0**](https://github.com/Oliv3rmoon/Belladonna) | Nightshade 2's PS5 Vulkan/RADV graphics and frame-pacing stack. | driver library |
| **NightMount 2.0** *(coming with Nightshade 2)* | Drop-in GPL-3.0 Nightshade Edition upgrade of ShadowMountPlus 1.7 with X-Ray telemetry, bounded fan cooling, and home-screen forwarders *(PS5 verification pending)*. | PS5 ELF daemon |

## Built on

[ProsperoLight](https://github.com/BlackBearRevived/ProsperoLight) 01.000.110 by BlackBearReloaded, a port of [Moonlight](https://moonlight-stream.org).

## Credits

- **[ProsperoLight](https://github.com/BlackBearRevived/ProsperoLight)**, by
  **BlackBearReloaded**, who created it and wrote
  it, with its contributors Nikita Dybov and Kris Escobar and everyone who tests it. Datura is their
  app with a new look and a new update source; the credit for it is theirs.
- **[Moonlight](https://moonlight-stream.org)** and
  [moonlight-common-c](https://github.com/moonlight-stream/moonlight-common-c) (limelight), whose
  protocol it speaks, and **[Sunshine](https://github.com/LizardByte/Sunshine)**, the host on the
  PC. All credit for the streaming protocol goes to the Moonlight developers and contributors.
- **[Nightshade](https://github.com/Oliv3rmoon/Nightshade)** and Physalis, whose palette, art
  code and GitHub update check this release reuses.
- Built with the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk) by John Törnblom
  (ps5-payload-dev). Third-party components, authors and licenses are listed in
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Thanks to the testers in the nightly Discord who try every test build and send logs.

## License

Datura is an unofficial release. ProsperoLight is made by BlackBearReloaded and its contributors; neither they, the Moonlight or Sunshine projects, nor Sony endorse Datura. It is free software under the GNU General Public License, version 3 or later, as ProsperoLight is ([LICENSE](LICENSE)).

Copyright © 2026 BlackBearReloaded. Licensed under GPL-3.0-or-later; see [LICENSE](LICENSE). Third-party components keep their own licenses. Binary releases on GitHub Releases are accompanied by their matching complete Corresponding Source archives.

## Disclaimer

- **No affiliation.** This is an independent homebrew project. It is not
  affiliated with, endorsed by, or sponsored by Sony Interactive Entertainment.
  "PlayStation", "PS5" and related marks are trademarks of Sony Interactive
  Entertainment Inc. This project is not affiliated with or endorsed by the Moonlight or Sunshine projects.
- **No proprietary material.** No Sony SDK, firmware, encryption keys or
  decrypted system modules are included.
- **No warranty.** This project is provided "as is", without warranty of any
  kind, to the extent permitted by law. See sections 15 and 16 of the GPL.
- **Use at your own risk.** Running homebrew requires a modified console, which
  may void its warranty, breach the platform's terms of service, or cause data
  loss.
- **Legal use only.** Use it only with hardware, accounts and content you own.
  This project does not support or enable piracy.

> [!IMPORTANT]
> This is an independent homebrew project, not an official Sony, Moonlight or Sunshine product. It requires a compatible homebrew-enabled console and includes no exploits, proprietary Sony SDK, firmware, keys or game assets. Use at your own risk and only with hardware and content you are entitled to use.

## AI assistance

This project was developed with AI assistance from OpenAI and/or Anthropic tools.

## Help it grow

Like Datura? **[Star it](https://github.com/Oliv3rmoon/Datura)** and **[join nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
