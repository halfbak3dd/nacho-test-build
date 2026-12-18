# nacho public test builds (RDNA 1 low-tier)

This is the public **test build** repository for untested low-tier `nacho` updates. It is **not
the stable release**. The stable low-tier build stays at
[halfbak3dnacho/nacho release nacho-v1.0.10](https://github.com/halfbak3dnacho/nacho/releases/tag/nacho-v1.0.10).

> **All builds here are UNTESTED on RDNA 1 hardware.** They passed offline unit/contract tests and
> code review only. No FPS, performance, stability or visual claim is made. Keep the standard
> package as your default/fallback: [nacho-low-tier.zip](https://github.com/halfbak3dnacho/nacho/releases/download/nacho-v1.0.10/nacho-low-tier.zip).

## Release: [nacho-testing-20261218](https://github.com/halfbak3dnacho/nacho-test-build/releases/tag/nacho-testing-20261218)

Both assets use the updated **Play Nacho Launcher v3** (`Play Nacho Launcher.exe`, 96,768 bytes,
SHA-256 `C2168C92426FE1EA2173DD86A8941D98A0CC57EB47531895ACF2F2141EF57176`).

### 1. Combined test build - start here
- Asset: [`nacho-public-test-20261218.zip`](https://github.com/halfbak3dnacho/nacho-test-build/releases/download/nacho-testing-20261218/nacho-public-test-20261218.zip)
  - size: 84,194,036 bytes
  - SHA-256: `052C828185D4EC3BF9DDC90710BCE1AAE392A03099140D15CC3934DBFFEDA32D`
- Sidecar: [`nacho-public-test-20261218.sha256.txt`](nacho-public-test-20261218.sha256.txt)
- Engine `bin\larp.exe` (16,671,232 bytes, SHA-256
  `A86A99661AF3553E5FEB291261E00C594101D4D6325C6B0F578D6B8059644704`): LumeGX 1.0.8
  (`d9b9e5e`) rebuilt with:
  - **F1** (#3349 unasked blob-only pipeline skip + #5242 background fill lane, Windows AMD only)
  - **F5** parallel DXC build pool (build-time only; 162 official shader-replace files unchanged)
  - **view-slack** 4 KiB typed-buffer view slack (intended stale fog/cloud fix; no shader change)
  - dstorage exact-fill test only (LumeGX 1.0.8 already handled it)
- Launcher: updated v3 with **GPU / TIER auto-detect** and **Options overlay** (frame rate,
  stream budget, controls/prompts including Auto follow device), plus themes and
  Saves / Open logs / Backup / Theme / Options / About.

### 2. Launcher-only update (official engine unchanged)
- Asset: [`nacho-launcher-v3-test.zip`](https://github.com/halfbak3dnacho/nacho-test-build/releases/download/nacho-testing-20261218/nacho-launcher-v3-test.zip)
  - size: 84,186,700 bytes
  - SHA-256: `E6051B3870247B51F5ABB3EBA9AEF584C61BAFD581DFB4D9588C12C25ED73BAF`
- Sidecar: [`nacho-launcher-v3-test.sha256.txt`](nacho-launcher-v3-test.sha256.txt)
- Same updated v3 launcher with the official LumeGX 1.0.8 engine binary and shaders unchanged.
  Use this if you want to isolate launcher feedback from the engine candidate.

## Please test and report

Read **[TESTING.md](TESTING.md)** for the full checklist. Report via
**[Issues](https://github.com/halfbak3dnacho/nacho-test-build/issues/new?template=testing-report.md)**
with the exact zip SHA, GPU/VRAM, driver, CPU/RAM, Windows version, fresh/warm cache, route/settings,
`logs\play.log` (zipped), screenshots for visual issues, and whether it crashed or looked worse.
RDNA 1 testers (RX 5000 series / related RDNA 1 Radeon Pro cards; 6-8 GB target) are wanted.
4 GB/3 GB cards are not validated and may not run well.

## Source and license

- Engine source: clean LumeGX 1.0.8 by gabztoo and contributors (GPL-3.0-or-later) plus the
  candidate patches tracked in the local build record (`nacho-build-record.txt` in the zip); see
  [upstream stable source notes](https://github.com/halfbak3dnacho/nacho/blob/main/SOURCE.md).
- Launcher source: `brother-build\launcher\nacho-v3\NachoLauncher.cs` (GPL-3.0-or-later);
  stable launcher source is in [halfbak3dnacho/nacho `launcher/`](https://github.com/halfbak3dnacho/nacho/tree/main/launcher).
- These test packages contain no game files. Not affiliated with Rockstar Games or Take-Two
  Interactive.
