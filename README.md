# RAtouch

<p align="center">
  <img src="apple/ios/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png" width="128" height="128" alt="RAtouch app icon">
</p>

<p align="center">
  <img alt="iPadOS 15+" src="https://img.shields.io/badge/iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="macOS Apple silicon source build" src="https://img.shields.io/badge/macOS-Apple%20silicon%20source%20build-0A84FF?logo=apple">
  <img alt="Vanilla Conquer source port" src="https://img.shields.io/badge/engine-Vanilla%20Conquer%20source%20port-FF9F0A">
  <img alt="Public alpha" src="https://img.shields.io/badge/status-public%20alpha-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="RAtouch setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the RAtouch Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**The original Red Alert engine on iPad and Apple silicon Mac, with a touch-first control system.**
Tap selects or orders. One finger drag-selects. Two fingers move the map. Pinch
zooms the presentation. A hold becomes the original right-click. A slim native
command deck supplies the keyboard actions and control groups an iPad otherwise
lacks. The campaigns, skirmish AI, movies, music, saves, production sidebar,
hotkeys and simulation rules remain engine-owned.

RAtouch is a fork of [Vanilla Conquer](https://github.com/TheAssemblyArmada/Vanilla-Conquer),
which aims to preserve the original executable behavior. RAtouch replaces
Vanilla Conquer's OpenAL dependency on Apple platforms with one SDL2 mixer, adds
a validated compatibility path for the Steam 2229840 archive layout, and
provides the native iPad and Mac apps. [Why RAtouch exists](docs/why-ratouch.md)
explains the control design and how RAtouch compares with OpenRA.

> [!IMPORTANT]
> This repository contains engine and platform code, project artwork and one
> reviewed gameplay capture. **It does not contain playable commercial game
> data.** You provide legally acquired compatible data on your own device.

> [!NOTE]
> **AI disclosure:** RAtouch uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns RAtouch's workflow, not the authorship of its upstream projects.

<p align="center">
  <img src="docs/images/ratouch-gameplay.png" alt="RAtouch running Red Alert on iPadOS with the native Commands tab beside the original production sidebar" width="100%">
  <br>
  <sub>Current iPadOS gameplay using locally supplied Red Alert data. Game data is not included.</sub>
</p>

<a id="unsigned-ipa"></a>
<a id="install-status"></a>
## Get RAtouch

The IPA on the [releases page](https://github.com/chrissotraidis/ratouch/releases)
contains no game data, so no build is needed. You import your own Red Alert
files in the app. [PadMint](https://github.com/chrissotraidis/padmint) lists
RAtouch with the same steps.

1. Download `RAtouch-v0.1.3-unsigned.ipa` from
   [v0.1.3](https://github.com/chrissotraidis/ratouch/releases/tag/v0.1.3) and
   check it against `RAtouch-v0.1.3-SHA256.txt`.
2. Sign and install it with your own Apple account using AltStore Classic,
   SideStore or Sideloadly. Free Apple account signatures normally expire and
   must be renewed.
3. Open RAtouch and choose your legally acquired Red Alert data in the native
   setup screen: MIX files, a folder containing them, or a supported ISO.

The IPA is an arm64 package for iOS and iPadOS 15.0 or newer. RAtouch is
designed and documented for iPad. The package metadata also permits iPhone
installation, but iPhone gameplay is not a supported product target. The
release includes no provisioning profile, certificate, commercial game data or
saves.

**Updating:** install over the existing app with the same signing identity to
keep the app container, including your imported data and saves.

**Mac:** RAtouch for Apple silicon Mac is a verified source build. There is no
downloadable DMG or TestFlight build yet. See the
[build instructions](docs/BUILDING.md).

## Current status

RAtouch **v0.1.3** (build 4) is a packaged public alpha. It shows the game the
right way up and full screen when iPadOS puts it on a TV or monitor as an
extended display. A build of this release was played on an iPad Pro over a
1280×720 TV in November 2026, and the release IPA was installed in place on
that iPad with its data kept. Touch and controller behavior is unchanged from
v0.1.2.

| Area | Current evidence |
| --- | --- |
| Gameplay | Intro, menus, Allied campaign, briefing, mission play, MCV deployment, structure production and placement, expansion menus, save/load and lifecycle autosave, with legally supplied Steam 2229840 data |
| iPad input | Direct selection and orders, two-finger pan, pinch zoom, long-press right-click, control groups, keyboard-free commands, hardware keyboard, pointer and touch settings, exercised in the Simulator |
| macOS input | Retina-aware pointer, configurable 25–200% speed, edge scrolling, native window and fullscreen, menus and clean-quit autosave |
| Data safety | Native folder, file and ISO picker, structural validation, known-file hashes, atomic import, staged replacement and save export |
| Automated proof | 26 tests, arm64 iPad Simulator build, macOS build and public-repository verification |

Physical-device acceptance, signed distribution and a long real-speaker audio
session remain open gates. The open checklist is
[remaining work](docs/remaining-work.md). Evidence is in
[build status](docs/build-status.md) and the
[engineering record](docs/engineering-record-2026-07-21.md).

## Frequently asked questions

<details>
<summary><strong>How do the touch controls work?</strong></summary>

One finger owns the original left-button actions, and two fingers own
navigation.

| Original assumption | RAtouch answer |
| --- | --- |
| Left mouse button | Tap to select, order or use the original UI. Drag one finger for box selection |
| Right mouse button | Hold one finger for the original deselect and context path |
| Edge scroll and mouse wheel | Drag two fingers to move the map. Pinch for presentation zoom, and double two-finger tap to return to fit |
| Modifier keys | One-shot Attack+, Move+, Add+ and Queue+ commands |
| Number keys and Control-number | Native assign and recall control groups 1–0 |

The command deck appears only during live gameplay and remembers its left or
right position. A hardware keyboard and pointer also work on iPad. See the
[input contract](docs/input-design.md) and [the two control models](docs/why-ratouch.md#two-apple-control-models).

</details>

<details>
<summary><strong>Which game data do I need?</strong></summary>

Legally acquired compatible Red Alert data. Known Steam 2229840 files are
accepted when filename, byte size and SHA-256 agree, and Steam 2229840 is the
only real-file layout signed off today. Unknown structurally valid archives are
kept as user-supplied data. See [asset provenance](docs/asset-provenance.md) and
[save compatibility](docs/save-compatibility.md).

</details>

<details>
<summary><strong>How is RAtouch different from OpenRA?</strong></summary>

[OpenRA](https://www.openra.net/about/) rebuilds and modernizes classic RTS games
for desktop and multiplayer. RAtouch keeps the original Red Alert simulation and
makes it work by touch on an iPad. OpenRA is the easier choice for a packaged Mac
download, modern quality-of-life changes or multiplayer. See the
[full comparison](docs/why-ratouch.md#ratouch-and-openra).

</details>

<details>
<summary><strong>Is there online multiplayer?</strong></summary>

No. The maintained Apple builds compile with networking disabled.

</details>

<details>
<summary><strong>Where are my files, and does RAtouch collect data?</strong></summary>

Imported game files, settings, provenance and saves stay in the app's local
Application Support container unless you export a save through Files. On a Mac
that is `~/Library/Application Support/Ratouch/vanillara`. The iPad privacy
manifest declares no tracking, collected data, tracking domains or
required-reason API use. RAtouch has no advertising or analytics. The source link
in the About view is the only web destination the app exposes, and opening it
is an explicit user action.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/ratouch/issues) with the app
version, your device and OS version, the data layout (without attaching the
data), the smallest reproduction sequence, expected and observed results, and
whether it happened in the Simulator, on a Mac or on a physical device. For
audio defects, include the exact action and timestamp.

Never attach MIX files, ISO images, saves, imported artwork, unreviewed gameplay
captures or signing material. Security-sensitive reports should also avoid game
data and personal save files.

## Build and contribute

Development uses an Apple silicon Mac with Homebrew, CMake and SDL2, plus full
Xcode for the iPad builds. Keep engine changes narrow, and say whether input
evidence came from the Simulator or physical hardware. After building, run the
maintained gates:

```sh
ctest --test-dir build/ratouch-macos --output-on-failure
python3 scripts/verify-public-repo.py
```

[Build instructions](docs/BUILDING.md) · [Contributing](CONTRIBUTING.md) ·
[Remaining work](docs/remaining-work.md) · [Input contract](docs/input-design.md) ·
[Gameplay compatibility loop](docs/gameplay-compatibility.md) ·
[PRD and build plan](docs/prd-build-plan.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for RAtouch and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/ratouch/issues)
with your device, its OS version and the steps that led to it.

## License

RAtouch is built on [Vanilla Conquer](https://github.com/TheAssemblyArmada/Vanilla-Conquer)
and keeps its portable engine architecture intact wherever possible. The source
is licensed under GPL-3.0 with the additional terms carried in
[License.txt](License.txt). Those terms grant no trademark or game-asset rights.
See the scoped [rights and licensing boundary](RIGHTS_AND_LICENSES.md). The
complete license text and source link are also available inside each build
through **RAtouch → About RAtouch** on macOS and **Commands → Controls → About &
license** on iPadOS.

## Legal

RAtouch is an independent, non-commercial project. It is not affiliated with,
endorsed by, or supported by Electronic Arts. Product names may be referenced
only to explain compatibility with data the user already owns.

The gameplay image above was supplied for this project and shows the app
running with locally provided game data. It is documentation, not a
redistribution of the game or a grant of rights in Electronic Arts material.
