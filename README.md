# nacho test build - launcher v3 candidate (RDNA 1 low-tier)

This is the public **test build** repository for the pending **nacho launcher v3** candidate
(Style B, "Nacho Medianoche"). It is **not the stable release**. The stable low-tier build is
[halfbak3dnacho/nacho release nacho-v1.0.10](https://github.com/halfbak3dnacho/nacho/releases/tag/nacho-v1.0.10).

## Test build

- Asset: [`nacho-launcher-v3-test.zip`](https://github.com/halfbak3dnacho/nacho-test-build/releases/download/nacho-testing-v3-20261217/nacho-launcher-v3-test.zip)
  - size: 84,179,417 bytes
  - SHA-256: `5EA700350C841BCF218CBA86B130726C75790417CCB59F1AD72438D96BCB7306`
- Sidecar: [`nacho-launcher-v3-test.sha256.txt`](nacho-launcher-v3-test.sha256.txt)
- Launcher inside: `Play Nacho Launcher.exe` (81,920 bytes, SHA-256
  `495AB0A6098512DAE06E5176375208FF00BB6175715BA2EEBEF99FFF9C425429`)
- Release page: [nacho-testing-v3-20261217](https://github.com/halfbak3dnacho/nacho-test-build/releases/tag/nacho-testing-v3-20261217)

## What changed

**Launcher only** - custom dark UI, chip/wordmark, profile card, four themes saved in
`nacho-theme.ini`, and `Saves`, `Open logs`, `Backup`, `Theme`, `Advanced`, `About` actions. It
keeps the same launch contract as the stable launcher and adds only `LARP_NACHO_THEME` (the
official LumeGX 1.0.8 engine ignores it; F10/F9 stay stock).

Unchanged: official LumeGX 1.0.8 engine binary, shaders, DLLs, saves/settings, first-run defaults.
No gameplay/renderer/shader/profile-default change; no performance claim.

Status: code/contract review passed and the launch contract test passes; this candidate has
**not yet been run on RDNA 1 hardware**. RDNA 1 testers (RX 5000 series / related RDNA 1 Radeon
Pro cards; 6-8 GB target) are wanted. 4 GB/3 GB cards are not validated and may not run well.
Upstream engine tests used an RX 5700 XT 8 GB; other Navi 10/12/14 cards are not confirmed.

## Test and report

Read **[TESTING.md](TESTING.md)** for the full checklist and reporting requirements. In short:

1. Verify the zip SHA-256, extract to a new empty folder (close the game first), and keep your
   stable package/saves as backup.
2. Run `Play Nacho Launcher.exe`; test the themes, PLAY launch, Saves, Open logs, Backup, Advanced,
   About, keyboard/mouse controls, and basic gameplay compared with stable if possible.
3. Report your result via **[Issues](https://github.com/halfbak3dnacho/nacho-test-build/issues/new?template=testing-report.md)**
   (use [TESTING-REPORT-TEMPLATE.md](TESTING-REPORT-TEMPLATE.md) if the template is not shown).
   Include GPU/VRAM, driver, CPU, RAM, Windows, package/exe hashes, steps, expected vs actual,
   screenshots, and `logs\play.log` / `logs\play-out.log` / `nacho-theme.ini` /
   `nacho-build-record.txt`. Review logs and screenshots for personal info; do not upload game
   files or copyrighted assets.

## Source and license

- Launcher source (stable): [halfbak3dnacho/nacho `launcher/`](https://github.com/halfbak3dnacho/nacho/tree/main/launcher)
- Engine source/upstream: LumeGX-RDNA1 by gabztoo and contributors (GPL-3.0-or-later); see
  `LICENSE` in the test zip and [upstream stable source notes](https://github.com/halfbak3dnacho/nacho/blob/main/SOURCE.md).
- This test package contains no game files. Not affiliated with Rockstar Games or Take-Two
  Interactive.
