# Datura — Release Pace & Roadmap

[← Back to README](../README.md) · [Open issues](https://github.com/Oliv3rmoon/Datura/issues) · [Changelog](../CHANGELOG.md)

<p align="center">
  <img src="images/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

## Official Release Pace (Project Quicksilver & Steady-State Cadence)

Datura (`PPSA99002`) launches as **Wave 2: Media & Streaming** of the 4-wave **Project Quicksilver** rollout, then runs on the **Monthly Media & Streaming** lane (**Week 3** of the 4-week rotating drop calendar):

| Wave / Cycle | Apps Shipping | Status / Focus |
| :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0: Moonbeam** *(this repo)*, **Physalis 2.0**, **Petunia 1.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne**, **Mandrake 2.0: Sovereign** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |
| **Ongoing — Week 3 (Monthly)** | **Nightshade 2** *(minor)* + **Mandrake** + **Datura** | Monthly 4K/120 streaming, VRR/pacing & PyroWave updates |

- **24–48h Emergency Hotfixes:** Out-of-band anytime for crashes, Rest Mode failures, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access (3–5 days early):** Verified `nightly` Discord Insiders receive builds at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** alongside complete GPL-3.0 Corresponding Source.
- **Public Distribution:** Datura `v2.0.0`+ ships publicly **1-click inside Solanum** via `https://nightly-store.nightly-ps5.workers.dev` (SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 source at `/v1/source/datura/<tag>/`).

---

## Feature Ideas & Direction (Inherited from ProsperoLight)

Datura (built on [ProsperoLight](https://github.com/BlackBearRevived/ProsperoLight)) aims to make PC game streaming feel natural on a PS5. The ideas below are **potential directions, not announced features, ranked commitments or delivery dates**. Implemented features belong in the README and changelog; active tasks and design discussion belong in GitHub issues.

### Stream experience

- In-stream quick menu for common host actions (for example, Alt+Tab, Escape and monitor selection).
- Fast resume of a previous session and improved recovery from network disconnects.
- Optional Wake-on-LAN and clearer connectivity diagnostics for offline PCs.
- Automatic bitrate selection informed by network conditions **and** the PS5 decoder's actual throughput.
- More helpful latency metrics, with clear separation between software timing and input-to-photon measurement.

### Picture and display

- Better upscaling choices and quality/performance comparisons for 1080p/1440p streams on a 4K TV.
- Simpler VRR mode selection where console/TV capabilities permit it, without hiding whether variable output actually succeeded (expanding on Datura 2.0's HEN `60 ↔ 120 Hz` & `40 FPS` pacing).
- Better host-display/HDR negotiation and compatibility with virtual display hosts.
- Broader testing across TVs, firmwares, SDR/HDR modes and wired/wireless networks.

### Input, audio and library

- More controller customization, including per-game profiles and remapping.
- Improved touchpad-as-trackpad and motion-control experiences, where supported by the host.
- Investigation of microphone, controller speaker and additional surround-audio paths.
- Library search/favorites and per-app stream preference profiles.
- Real-PS5 validation of Datura 2.0's NightMount 2.0 1-click PS5 home-screen forwarders (`NSHD00xxx`).

### Contribute an idea

Before requesting a feature, check [existing issues](https://github.com/Oliv3rmoon/Datura/issues). Include the user problem, desired behavior, firmware, host type, and any relevant hardware constraints. Hardware testing is especially valuable for display, VRR and controller work.
