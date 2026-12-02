# Building RAtouch

These are the developer build steps. Players can install the published IPA as
described in the [README](../README.md#get-ratouch).

## Requirements

- A Mac with Apple silicon. This is the configuration currently verified.
- macOS: [Homebrew](https://brew.sh), CMake, and SDL2.
- iPad Simulator: full Xcode with an iPadOS Simulator runtime. The build targets iPadOS 15.0 or newer.
- Legally acquired compatible Red Alert data. No commercial data is downloaded by the build.

## macOS

Build the focused Apple target, run its tests, and open the app:

```sh
brew install cmake sdl2

cmake -S . -B build/ratouch-macos \
  -DBUILD_VANILLATD=OFF \
  -DBUILD_VANILLARA=ON \
  -DBUILD_TESTS=ON \
  -DSDL_AUDIO=ON \
  -DOPENAL=OFF \
  -DNETWORKING=OFF

cmake --build build/ratouch-macos --parallel
ctest --test-dir build/ratouch-macos --output-on-failure
python3 scripts/verify-public-repo.py
open build/ratouch-macos/RAtouch.app
```

For the repeatable gameplay-focused regression and live scenario sequence, see
the [gameplay compatibility loop](gameplay-compatibility.md):

```sh
./scripts/run-gameplay-loop.sh quick
```

The app is produced at `build/ratouch-macos/RAtouch.app` and stores imported data, settings, and saves under `~/Library/Application Support/Ratouch/vanillara`. On a clean launch, its native picker accepts legally acquired MIX files, an ISO, or a folder and installs validated data through the same transactional importer used on iPadOS.

## iPad Simulator

Open Simulator and boot an iPad, then build, install, and launch RAtouch:

```sh
open -a Simulator
./scripts/build-ios-simulator.sh
xcrun simctl install booted build/ios-simulator/Debug/vanillara.app
xcrun simctl launch booted com.chrissotraidis.ratouch
```

The build script also prints the generated `.app` path. On first launch, choose legally acquired MIX files, a folder containing them, or a supported ISO in the native setup screen. Nothing is copied into the app bundle at build time.

## Unsigned IPA

To rebuild the release package from source on a Mac with full Xcode installed:

```sh
./scripts/package-ios-ipa.sh
```

The script creates a clean Release-iphoneos arm64 app with networking disabled, verifies the bundle metadata, license, privacy manifest, unsigned state, and absence of commercial game/save extensions, then writes the IPA and a SHA-256 checksum file to `build/release/`.

## Game data in development

RAtouch intentionally ships empty. Imported files stay in the app's Application Support container and are excluded from source, CI, and release artifacts. Keep local reference data in [`ref/`](../ref/README.md), which is ignored.

Never commit MIX files, ISO images, save files, or imported artwork. New gameplay screenshots require explicit maintainer review and must not expose personal data. The single README capture is the reviewed public exception.

- [Asset provenance and deterministic mapping](asset-provenance.md)
- [Save compatibility contract](save-compatibility.md)
- [Product requirements and phased build plan](prd-build-plan.md)
- [Technical and legal feasibility report](feasibility-report.md)

## Verification

The current source builds with networking disabled, passes all 26 automated tests, and passes the repository asset/link audit. Simulator and build evidence are not presented as physical-device certification.

GitHub-hosted jobs are configured, but the latest runs were stopped before checkout because of an account billing/spending-limit restriction. The commands above are the same local gates used for the current passing result. Hosted-runner status is not presented as source validation until those jobs can start.

The authoritative open checklist is [Remaining work](remaining-work.md). The next locally executable case is `AUDIO-01`: complete a 30-minute real-speaker session across music, EVA speech, construction, combat, Options, hide/restore, and save/load.

## Repository guide

| Path | Purpose |
| --- | --- |
| `apple/ios/` | Native iPad setup, command deck, control groups, settings, lifecycle, and app metadata |
| `apple/macos/` | Native Mac menus, settings, data management, and app metadata |
| `apple/shared/` | Transactional importer, manifest, MIX validation, and ISO support shared by both apps |
| `common/wwtouch.*` | Platform-neutral gesture recognizer and touch action model |
| `tests/` | Gesture, geometry, lifecycle, settings, importer, audio, save, and regression coverage |
| `docs/` | Product contract, engineering record, current technical evidence, reviewed public images, provenance, and compatibility notes |
| `ref/` | Local-only game-data workspace. Everything except its policy files is ignored |
