# Why RAtouch exists

<p align="center">
  <img src="images/ratouch-banner.png" alt="RAtouch — an original touch, pointer, and radar-inspired banner" width="100%">
</p>

RAtouch is an Apple-platform port of the original Red Alert engine with one central goal: make a keyboard-and-mouse RTS genuinely playable by touch without redesigning the game underneath it.

Running Red Alert on modern hardware is a solved problem. Making its original interaction model feel good on a sheet of glass is not.

The game assumes a precise pointer, two mouse buttons, keyboard modifiers, number groups, edge scrolling, and hotkeys that have no natural iPad equivalent. Simply turning every finger contact into a mouse click leaves selection, camera movement, right-click actions, queued orders, and recovery controls fighting one another.

RAtouch treats that as the product problem:

| Original assumption | RAtouch answer |
| --- | --- |
| Left mouse button | Tap to select, order, or use the original UI. Drag one finger for anchored box selection |
| Right mouse button | Hold one finger for the original deselect/context path |
| Edge scroll and mouse wheel | Drag two fingers for proportional map movement. Pinch for presentation zoom |
| Modifier keys | One-shot Attack+, Move+, Add+, and Queue+ commands |
| Number keys and Control-number | Native assign/recall control groups 1–0 |
| Desktop menus and loose files | Native Apple lifecycle, Files import, autosave, safe areas, pointer support, and accessibility metadata |

The result is not a mobile remake and not a layer of permanent virtual keyboard buttons. It is the original simulation with a deliberately translated control surface.

## RAtouch and OpenRA

[OpenRA](https://www.openra.net/about/) is a mature, cross-platform reimagining of classic RTS games. It modernizes the interface and gameplay with features such as attack-move, stances, fog of war, veterancy, revised production, multiplayer balance, replays, observers, and integrated online play.

RAtouch takes a different path.

RAtouch is a fork of [Vanilla Conquer](https://github.com/TheAssemblyArmada/Vanilla-Conquer), not a fork of OpenRA. That distinction matters: Vanilla Conquer aims to preserve the original executable behavior, while OpenRA explicitly evolves the rules and interface. Upstream Vanilla Conquer also still documents OpenAL as a macOS dependency and does not support repackaged Steam/Ultimate Collection data. [Apple deprecated OpenAL](https://developer.apple.com/videos/play/wwdc2019/508/) in macOS 10.15, so RAtouch replaces that dependency with one SDL2 mixer and adds a validated compatibility path for the known Steam 2229840 archive layout.

| | RAtouch | OpenRA |
| --- | --- | --- |
| Primary goal | Preserve the original Red Alert simulation while making it work naturally on Apple hardware, especially iPad | Rebuild and modernize classic RTS games for contemporary desktop play and multiplayer |
| Gameplay foundation | Vanilla Conquer and the original engine behavior | A separately developed engine with intentionally evolved rules and balance |
| Touch approach | Dedicated iPad app, gesture recognizer, presentation zoom, keyboard-free command deck, control groups, safe-area UI, lifecycle handling, and native Files flow | Some touch-accessible desktop UI, including a unit control bar. No official iPadOS or iOS release |
| macOS today | Verified source build. Signed DMG is planned | Packaged, supported download available now |
| Online play | Disabled in the maintained Apple builds | Integrated online multiplayer and community maps/mods |

OpenRA is the better choice today if you want the easiest Mac installation, modern quality-of-life changes, or multiplayer. RAtouch is for players who want the original game behavior, or who want to play that original game directly on an iPad without pretending a finger is a mouse.

OpenRA's own project pages describe its gameplay as evolved from the classic releases, list official downloads for Windows, macOS, and Linux, and document a touch-accessible desktop control bar. See [About OpenRA](https://www.openra.net/about/), [official downloads](https://www.openra.net/download/), and its [touch-accessibility announcement](https://www.openra.net/news/10th-anniversary/).

## Touch is the product

<p align="center">
  <img src="images/touch-controls.svg" alt="RAtouch gesture map: tap and one-finger drag; two-finger pan and pinch; keyboard-free command deck and control groups" width="100%">
</p>

One finger owns the original left-button semantics. Two fingers own navigation. That separation is the core rule: selecting units should not also move the camera, and moving the camera should not accidentally issue orders.

The recognizer adds an intent dead zone before two-finger movement, samples both contacts before deciding between pan and pinch, rejects touches in presentation letterboxing, drains interrupted gestures cleanly, and keeps direct touch from triggering the original mouse-edge camera path. Pinch changes only presentation scale. It does not alter simulation scale.

The native command deck appears only during live gameplay. It exposes actions that are materially difficult without a keyboard, remembers its left/right position, stays clear of the original production sidebar, scales with Dynamic Type, and disappears while Options, confirmations, score screens, or the main menu own input. Armed one-shot commands cancel on settings, backgrounding, and other ownership changes instead of leaking into the next map tap.

The complete gesture state machine, overlay rules, hotkey coverage, and physical-device gates live in [the input and gameplay refinement contract](input-design.md).

## Two Apple control models

<p align="center">
  <img src="images/platforms.svg" alt="macOS uses pointer precision and original hotkeys; iPadOS uses direct touch, control groups, and an accessible command deck" width="100%">
</p>

| | macOS | iPadOS |
| --- | --- | --- |
| Primary input | Mouse or trackpad + original hotkeys | Direct touch. Hardware keyboard and pointer also supported |
| Selection | Click or pointer drag | Tap or one-finger drag |
| Map movement | Edge scroll, keys, pointer | Distance-proportional two-finger drag. Direct touch never triggers edge scroll |
| Context / deselect | Right-click | Hold one finger |
| Display zoom | Native window and fullscreen controls | Pinch through fit, 1.5×, and 2×. Double two-finger tap returns to fit |
| Keyboard actions | Original keyboard available | Native command deck, one-shot modifiers, and ten control-group slots |
| Game data | Native first-run picker into Application Support | Native Files picker into Application Support |
| Presentation | Resizable Retina-aware window and fullscreen | Fullscreen landscape with safe-area-aware overlays |

The simulation is shared. The control surface is designed for the device in front of it.

## Built, played, measured

| Native apps | Touch evidence | Runtime proof | Public boundary |
| --- | --- | --- | --- |
| Apple-silicon macOS app and arm64 iPad Simulator app | Tap, drag, hold, two-touch pinch/reset, command deck, control groups, pointer, and keyboard exercised in live missions | 26 automated tests plus documented Mac and iPad Simulator playtests | One reviewed gameplay capture. Playable commercial data stays local and ignored |

The first end-to-end build was completed in a 20-hour proof-gated session: implementation, repeated campaign and skirmish play, input tuning, lifecycle checks, crash repair, documentation, and publication. Read the concise [engineering record](engineering-record-2026-07-21.md) or the complete [runtime evidence log](build-status.md).

| Area | Current evidence |
| --- | --- |
| Gameplay | Intro, menus, Allied campaign, briefing, mission play, MCV deployment, two-stage structure production and placement, expansion menus, save/load, and lifecycle autosave exercised with legally supplied Steam 2229840 data |
| iPad input | Direct selection and orders, two-finger pan, pinch zoom, long-press right-click, control groups, keyboard-free commands, hardware keyboard, pointer, and touch settings exercised in Simulator |
| macOS input | Retina-aware absolute pointer synchronization, configurable 25–200% speed, edge scrolling, native window/fullscreen, menus, and clean quit autosave |
| Data safety | Native folder/file/ISO picker, structural validation, known-file hashes, atomic import, zero-copy Steam archive compatibility, provenance receipt, staged replacement, and save export |
| Audio and UI | One SDL2 game/movie mixer, underrun regression coverage, expansion-disc sound-bank reload, stable nested-MIX backing, focus-safe pause/resume, native command deck, Dynamic Type controls, display and volume settings, and bundled license views |
| Automated proof | 26 tests, arm64 iPad Simulator build, macOS build, and public-repository hygiene verification |

The July 28 audio repair is recorded in [build status](build-status.md) and the [feasibility report](feasibility-report.md). It is build and automated evidence, and the real-speaker soak remains in [remaining work](remaining-work.md).

## Availability and next step

| Platform | Available now | Public distribution target |
| --- | --- | --- |
| macOS | Verified Apple-silicon source build | Developer ID–signed and notarized DMG |
| iPadOS | Unsigned IPA plus verified arm64 iPad Simulator source build | Physical-device beta, then TestFlight and an App Store attempt |
| iPhone | Not a supported product target | No commitment until an explicit interaction and UI-quality gate passes |

The IPA contains the arm64 app, icon, license, and privacy manifest, but no commercial game data, signing identity, or provisioning profile. It is not a universal click-to-install App Store package: sideloading requires signing it with your own Apple account.

## Direction

The next refinements are proof-gated:

1. play on physical iPads and tune drag thresholds, pan direction, hold timing, Pencil, trackpad, haptics, accessibility, thermals, and audio interruption
2. keep running campaign and skirmish sessions around selection, orders, scrolling, zoom, command-deck recovery, control groups, save/load, and lifecycle
3. package the verified Mac build as a signed and notarized DMG with a clean first-run data-import experience
4. complete signed physical-iPad acceptance, then move through a focused beta and TestFlight before attempting App Store distribution
5. preserve reproducible tests, honest platform labels, and a public repository free of playable commercial data

The live open queue is in [Remaining work](remaining-work.md). The original product sequence and acceptance rationale remain in the [PRD and build plan](prd-build-plan.md).
