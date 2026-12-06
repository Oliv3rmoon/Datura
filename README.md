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
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><img src="https://img.shields.io/badge/WAVE%202-INSIDER%20LIVE%20(v2.0.0)-e82252?style=for-the-badge&labelColor=12131b" alt="Wave 2: Datura 2.0 Moonbeam Live on Nightly Insider"></a>
  <a href="https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0"><img src="https://img.shields.io/badge/PUBLIC%20VIA-SOLANUM%20(~DEC%208)-924eff?style=for-the-badge&labelColor=12131b" alt="Public via Solanum ~Dec 8"></a>
  <a href="https://discord.gg/pSqgRU3YP9"><img src="https://img.shields.io/badge/NIGHTLY-DISCORD-924eff?style=for-the-badge&logo=discord&logoColor=white&labelColor=12131b" alt="Discord: join nightly"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-GPL--3.0-6b7280?style=for-the-badge&labelColor=12131b" alt="License: GPL-3.0-or-later"></a>
  <a href="https://buymeacoffee.com/oliv3rmoon"><img src="https://img.shields.io/badge/SUPPORT-BUY%20A%20COFFEE-e82252?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=12131b" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><strong>Wave 2 Insider Early Access (2.0: Moonbeam)</strong></a> ·
  <a href="docs/ROADMAP.md"><strong>Release Pace &amp; Roadmap</strong></a> ·
  <a href="https://github.com/Oliv3rmoon/Datura/releases/tag/01.001.002">Legacy 01.001.002</a> ·
  <a href="https://discord.gg/pSqgRU3YP9">Join nightly</a>
</p>

> [!IMPORTANT]
> **Project Quicksilver Wave 2: Datura 2.0: Moonbeam (`v2.0.0` / `02.000.000` / `PPSA99002`) is LIVE on [Nightly Insider Early Access](https://nightly-insider.nightly-ps5.workers.dev) — launching publicly 1-click inside [Solanum](https://github.com/Oliv3rmoon/Solanum) ~Dec 8!**
> Datura 2.0 passed host/SDK verification *(physical PS5 hardware confirmation underway through Nightly Insiders)* with true HEN `60 ↔ 120 Hz` & locked `40 FPS` on `120 Hz` native AGC pacing (plus PyroWave/RADV `120 Hz`/VRR negotiation and clean `60 Hz` exit restore), a hardened PS5 self-updater with post-swap verification & `update-last.log`, **NightMount 2.0** X-Ray telemetry, bounded proactive cooling (`60–85 °C`) & 1-click `NSHD00xxx` PS5 Home forwarders, **Project Quicksilver Moonbeam** glass UI & 3-sparkline stream HUD, **18 offline Living Seasons**, **DualSense battery % HUD**, paired LAN phone companion, and **one-click redacted diagnostics export** — while keeping `/data/prosperolight` and all your saved PCs, pairings, and settings intact.
> **How to get it:** Verified `nightly` Discord Insiders can download `v2.0.0` (with matching GPL-3.0 Corresponding Source) today at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)**. Public launch opens **1-click inside [Solanum 1.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** via `https://nightly-store.nightly-ps5.workers.dev` (~Dec 8, SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 source at `/v1/source/datura/v2.0.0/`). Legacy **[01.001.002](https://github.com/Oliv3rmoon/Datura/releases/tag/01.001.002)** remains archived on GitHub Releases.

<p align="center"><sub>If Datura works for you, a ⭐ on GitHub helps other PS5 owners find it.</sub></p>

---

Datura is a native game-streaming client for the PS5, and a Nightshade app by **[Oliv3rmoon](https://github.com/Oliv3rmoon)**: run Sunshine on your PC, pair once, and play your games and your desktop on the console. Full history is in the [changelog](CHANGELOG.md), and the shipping schedule is in the **[Release Pace & Roadmap](docs/ROADMAP.md)**.

## Why Datura

- **Native PS5 video.** Hardware-decoded H.264 and HEVC, HDR10 included, at 1080p, 1440p or 4K, and at 30, 60, 90 or 120 FPS (or any rate from 30 to 120), with HEN `60 ↔ 120 Hz` and locked `40 FPS` on `120 Hz` (native AGC) in 2.0.
- **Smooth by design.** Frame pacing in three modes (Unpaced, Paced and Paced+VRR), and an optional PyroWave GPU decoder for hosts that support it.
- **Limits that were measured.** On one test setup, native 4K HEVC at 120 FPS stayed smooth up to 80 Mbps and froze above 100 Mbps. The [performance guide](docs/PERFORMANCE_GUIDE.md) has the numbers for each frame rate, and says where they stop applying.
- **Up to four DualSense controllers,** with haptics and adaptive triggers, plus a USB keyboard and mouse, an on-screen keyboard and a controller-driven mouse mode.
- **A launcher made for the couch.** Your PCs found on the network, several saved, with their application artwork, **NightMount 2.0** 1-click home-screen forwarders (`NSHD00xxx`), a 3-sparkline performance overlay and 31 languages.
- **Project Quicksilver Moonbeam look.** Sculpted obsidian glass panels with ruby-crimson & amethyst accents, 18 offline Living Seasons, and DualSense battery % HUD.
- **Seamless updates via Solanum.** Public `2.0.0`+ releases install and update 1-click inside **Solanum** with SHA-256 verification while keeping the title ID (`PPSA99002`) and data folder (`/data/prosperolight`) intact.

## Release Pace & Roadmap

<p align="center">
  <img src="docs/images/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

Datura ships as **Wave 2: Media & Streaming** of the 4-wave Project Quicksilver launch, then runs on the **Monthly Media & Streaming** lane (**Week 3** of the 4-week rotating drop calendar — full details in **[docs/ROADMAP.md](docs/ROADMAP.md)**):

| Wave / Cycle | Apps | Status / Lane |
| :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0: Moonbeam** *(this repo)*, **Physalis 2.0**, **Petunia 1.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne**, **Mandrake 2.0: Sovereign** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |
| **Ongoing — Week 3** | **Nightshade 2** *(minor)* + **Mandrake** + **Datura** | **Monthly Lane** (4K/120 streaming, VRR/pacing & PyroWave updates) |

- **24–48h Emergency Hotfixes:** Out-of-band anytime for crashes, Rest Mode issues, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access (3–5 days early):** Verified `nightly` Discord Insiders receive every build at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** with matching GPL-3.0 Corresponding Source.

## Install

You need a PS5 with a compatible homebrew environment and title loader already set up. Datura does not install or provide an exploit.

### Option A — 1-Click Inside Solanum *(Public ~Dec 8)*
1. Install **[Solanum 1.0: Herbarium + NightMount 2.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** once on your PS5.
2. Open **Solanum** → **Datura** and select **Install**.

### Option B — Nightly Insider Early Access *(Live Today)* or Legacy Manual Install
1. Close the app if it is running.
2. Download `PPSA99002.zip` for **Datura 2.0: Moonbeam** from **[nightly insider](https://nightly-insider.nightly-ps5.workers.dev)** (verified `nightly` Discord Insiders — complete GPL-3.0 Corresponding Source included) — or grab legacy **[01.001.002](https://github.com/Oliv3rmoon/Datura/releases/tag/01.001.002)** from GitHub Releases — and unzip it.
3. Copy its `PPSA99002` folder over your current one (`/data/homebrew/PPSA99002`), replacing the files, with permissions `777` recursively.

It keeps the original's title ID, so it installs over the original and your PCs, pairing and settings stay as they are. The home screen calls it **Datura**; the new icon and pictures show once the title is registered again (remove its old registration from the home screen and let your loader, such as NightMount / ShadowMountPlus, register it). To go back, copy an [official release](https://github.com/BlackBearRevived/ProsperoLight/releases) over it the same way. Don't leave a `PPSA99002.exfat` or `PPSA99002.ffpfsc` mounted beside the folder.

**Then:** start Sunshine, or a compatible host, on your PC (a wired network is strongly recommended). Open Datura, choose the PC it found or add its address, and enter the pairing PIN in the host's web interface. Open **Games** and choose an app or Desktop. Hold the touchpad down until it clicks and press **L1** to end the stream and return to the launcher. The [user guide](docs/USER_GUIDE.md) covers pairing, controllers, settings and saved data.

### Updates

Public `2.0.0`+ releases update 1-click inside **Solanum** via `https://nightly-store.nightly-ps5.workers.dev` (SHA-256 pinned in `Solanum-Catalog`, with public GPL-3.0 Corresponding Source at `/v1/source/datura/<tag>/`), while Insider Early Access builds deliver matching GPL-3.0 source at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)**. Your data in `/data/prosperolight` is never touched.

## Docs

| For | Start here |
| --- | --- |
| **Players** | [User guide](docs/USER_GUIDE.md) · [Performance guide](docs/PERFORMANCE_GUIDE.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) |
| **Advanced users** | [PyroWave](docs/PYROWAVE.md) · [DualSense](docs/DUALSENSE.md) · [Frame pacing tests](docs/PACING_TEST_MATRIX.md) · [Home-screen forwarders](docs/FORWARDER.md) |
| **Developers** | [Getting started](docs/GETTING_STARTED.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) · [Deployment](docs/DEPLOYMENT.md) |
| **Maintainers** | [Configuration](docs/CONFIGURATION.md) · [Validation](docs/VALIDATION.md) · [Release packaging](docs/RELEASE_ZIP.md) · [Contributing](CONTRIBUTING.md) |
| **Project** | [Changelog](CHANGELOG.md) · [Release Pace & Roadmap](docs/ROADMAP.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) |

## Requests, bugs and support

- **Ask for a fix or a feature:** [open an issue](https://github.com/Oliv3rmoon/Datura/issues/new/choose), or ask in **[nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
- **Bugs in my releases:** open an issue here. Turn on **Diagnostic logs** in Settings first (or use one-click redacted diagnostics export in 2.0); the About page shows where the logs are. Leave pairing PINs, host names and addresses out.
- **If my work helps you,** you can [buy me a coffee](https://buymeacoffee.com/oliv3rmoon).

## The Nightshade family

<p align="center">
  <img src="docs/images/quicksilver-family-rollout.jpg" width="100%" alt="Project Quicksilver — The Nightshade Family Rollout: all seven sculpted obsidian-glass PS5 homebrew apps">
</p>

All eight public repositories and **NightMount 2.0** by **[Oliv3rmoon](https://github.com/Oliv3rmoon)** ship under **Project Quicksilver** — one obsidian visual language, one Discord ([nightly](https://discord.gg/pSqgRU3YP9)):

| App | What it is | Wave / Status | Title ID / Role |
| --- | --- | --- | --- |
| [**Nightshade 2**](https://github.com/Oliv3rmoon/Nightshade) | Multi-system PS5 emulator hub (Switch verified on PS5; 32 in dev, 1 planned) | **Wave 4** · LIVE Insiders (Public ~Dec 10) | `PPSA99008` |
| [**Dulcamara**](https://github.com/Oliv3rmoon/Dulcamara) | 17-engine RPG, visual novel, IF & Infinity Engine hub (**3.0: Nocturne**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA75483` |
| [**Physalis**](https://github.com/Oliv3rmoon/Physalis) | Live TV, IPTV playlists, Xtream, MPEG-2 & Plex (**2.0: Lantern**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99003` |
| **Datura** *(this repo)* | Moonlight PC-to-PS5 game streaming up to 4K 120 FPS (**2.0: Moonbeam**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99002` |
| [**Mandrake**](https://github.com/Oliv3rmoon/Mandrake) | PlayStation 1 emulation with SwanStation & Beetle PSX (**2.0: Sovereign**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA98510` |
| [**Solanum**](https://github.com/Oliv3rmoon/Solanum) ([catalog](https://oliv3rmoon.github.io/Solanum-Catalog/)) | Open-source PS5 homebrew store backed by 155 SHA-256-pinned apps (**1.0: Herbarium**) | **Wave 1** · **LIVE Public + Insiders** | `PPSA76526` |
| [**Petunia**](https://github.com/Oliv3rmoon/Petunia) | Native PS5 internet radio client powered by Radio Browser (**1.0: Resonance**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99017` |
| [**Belladonna 2.0**](https://github.com/Oliv3rmoon/Belladonna) | Nightshade 2's PS5 Vulkan/RADV graphics & `60 ↔ 120 Hz` pacing stack | **Wave 4** · LIVE Insiders (Public ~Dec 10) | driver library |
| **NightMount 2.0** *(bundled in Wave 1)* | Drop-in GPL-3.0 upgrade of ShadowMountPlus 1.7 with X-Ray telemetry, bounded fan cooling & auto-rescans | **Wave 1** · **LIVE Public + Insiders** | PS5 ELF daemon |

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
  code and update tooling this release reuses.
- Built with the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk) by John Törnblom
  (ps5-payload-dev). Third-party components, authors and licenses are listed in
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Thanks to the testers in the nightly Discord who try every test build and send logs.

## License

Datura is an unofficial release. ProsperoLight is made by BlackBearReloaded and its contributors; neither they, the Moonlight or Sunshine projects, nor Sony endorse Datura. It is free software under the GNU General Public License, version 3 or later, as ProsperoLight is ([LICENSE](LICENSE)).

Copyright © 2026 BlackBearReloaded. Licensed under GPL-3.0-or-later; see [LICENSE](LICENSE). Third-party components keep their own licenses. Complete matching Corresponding Source archives accompany every Insider build, public Solanum release (`https://nightly-store.nightly-ps5.workers.dev/v1/source/datura/<tag>/`), and legacy GitHub Release.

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
