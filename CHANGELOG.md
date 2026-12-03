# Changelog

All notable Diorama MR changes will be documented in this file.

## Unreleased

## 0.1.0-alpha.6 - 2026-12-03

### Added

- Added host-selected progressive co-op weapon and Force presets. **Balanced**
  is now the minimum for both players, with optional explosives, full arsenal,
  Light Master, Dark Master, and All Powers upgrades.

### Fixed

- Preserved the guest's diorama placement across death, mission restart, and
  same-map game-state reloads instead of reopening into a dark or misplaced
  scene.
- Prevented redundant remote-character rebuilds and synchronized late-joining
  character animation progress with the host.
- Recalibrated observer-relative joystick orientation for host and guest after
  respawns, map reloads, scripted camera returns, time rewinds, and player
  discontinuities.
- Reapplied the selected co-op weapons, ammunition, jump level, and Force
  powers to both players after joining, death, or restart.

### Changed

- Removed the unsafe co-op story-default loadout. Direct co-op level starts now
  always provide at least the balanced Level Select capabilities.
- Updated the public package to Android version code `113` and release version
  `0.1.0-alpha.6`.

## 0.1.0-alpha.5 - 2026-11-25

### Added

- Added experimental two-player Jedi Academy campaign co-op for two Meta Quest
  headsets on the same LAN, including in-headset host discovery, joining,
  synchronized campaign state, remote players, enemies, animation, world
  changes, music, dialogue, and per-headset diorama rendering.
- Added selectable co-op starting loadouts for weapons, ammunition, inventory,
  and Force powers while retaining a story-default option.
- Added a solo level-select menu for launching campaign maps directly without
  advancing through an existing save.
- Added tabletop joystick controls for speeders, mounts, remote/emplaced
  turrets, and contextual re-entry into nearby vehicles.

### Fixed

- Restored MP3 music and campaign dialogue while preserving the Quest-native
  48 kHz output path through 44.1-to-48 kHz boundary resampling.
- Fixed guest crashes, missing BSP/world rendering, animation timing, saber and
  jump behavior, remote colors, map bootstrap state, PVS culling, and permanent
  campaign-state synchronization across the two co-op headsets.
- Fixed solo level-select startup and save-load compatibility regressions.

### Changed

- Replaced the inherited Team Beef cow launcher icon with centered Jedi Academy
  Diorama MR artwork and changed the Quest launcher label to
  **Jedi Academy Diorama MR**.
- Updated the public package to Android version code `97` and release version
  `0.1.0-alpha.5`.

## 0.1.0-alpha.4 - 2026-11-13

### Fixed

- Matched Quest audio output to the native 48 kHz mixer rate and recovered the
  OpenAL device only after a confirmed disconnect, including safer XR pause and
  resume handling.
- Kept tabletop weapon, lightsaber, movement, and other spatial effects audible
  at room scale while preserving headset-relative stereo direction and a 30%
  distance floor.
- Removed BSP fog and explicit weather-fog clouds from the tabletop view while
  preserving rain, acid rain, snow, smoke, sand, and other useful effects.

### Changed

- Prepared the source repository for public access with centralized
  third-party notices, a security-reporting policy, portable signing-tool
  discovery, and stronger local-secret ignore rules.
- Updated the public package to Android version code `96` and release version
  `0.1.0-alpha.4`.

## 0.1.0-alpha.3 - 2026-11-08

### Fixed

- Kept lightsabers, weapon/Force radial selectors, shots, weapon trails, and
  particles visible from every Diorama MR observer angle when gameplay is
  inside a BSP fog volume and the external headset camera is outside it.
- Prevented the lightsaber core from collapsing into zero-area geometry when
  the camera, hilt, and blade tip become nearly collinear.

### Changed

- Updated the public package to Android version code `95` and release version
  `0.1.0-alpha.3`.

## 0.1.0-alpha.2 - 2026-11-04

### Added

- Modern Windows Explorer folder selection in the installer, with the legacy
  folder tree retained only as a compatibility fallback.

### Changed

- Made the Diorama MR and immersive VR control guides directly accessible from
  the play-mode page, kept the legacy Controls Help entry always visible, and
  reflowed the remaining play-mode descriptions into headset-safe lines.
- Updated the public package to Android version code `94` and release version
  `0.1.0-alpha.2`.

## 0.1.0-alpha.1 - 2026-10-27

### Fixed

- Reflowed the in-game Diorama MR control guide into short, explicit lines so
  every instruction remains visible on the headset menu surface.
- Sequenced first-run storage permission before OpenXR startup so the Quest
  permission screens no longer race the mixed-reality session.
- Added automatic passthrough recovery when permission or session transitions
  interrupt its initial creation or activation.

### Added

- Shared Galatea Diorama Mods installer icon in lime green and electric purple,
  replacing the inherited game-specific Windows executable icon.
- Permanent Galatea Android release signing with a 4096-bit RSA certificate,
  protected local configuration, separate recovery backup, and one-command
  repeatable public builds.
- English website release copy covering downloads, requirements, installation,
  source availability, attribution, checksums, alpha status, and issue reports.
- Updated the Windows installer to Galatea Diorama Installer engine 1.2.1,
  including automatic Quest USB monitoring with distinct disconnected,
  authorization, offline, and ready states.
- A cancel button for the installer's full fixed-drive game search, preserving
  manual folder selection when scanning large disks takes too long.
- Branded Galatea Diorama Mods installer interface with a reusable product
  profile for future diorama projects.
- Mixed-reality miniature presentation for Jedi Academy on Meta Quest.
- Native passthrough with a transparent sky and clean premultiplied-alpha
  composition.
- Fixed 6DoF world anchor and miniature-scale stereo rendering.
- One-hand drag and two-hand move, rotate, and scale interactions.
- Player-character pivot for two-hand rotation and scaling.
- Observer-to-avatar movement orientation.
- Dominant-hand weapon aiming and off-hand Force aiming.
- Dominant-hand B and off-hand Y hold actions for the weapon and Force radial
  selectors in the default right-handed Diorama MR layout.
- Galatea Diorama Mods attribution in the app credits, mode setup page,
  installer, and project documentation.
- Contextual avatar-centered Use support for panels, triggers, and low scripted
  objects.
- Player-focused visibility, PVS, LOD, shadows, effects, doors, movers, NPCs,
  and server snapshots.
- Stable 2D cutscene presentation.
- In-game switching between Diorama MR and the inherited immersive VR mode.
- Automatic transform and control resets after respawns, loads, scripted
  transitions, and mode changes.
- Windows installer prototype with Steam/GOG detection, manual folder selection,
  ADB installation, PK3 validation, copy verification, and automatic launch.

### Changed

- Standardized the first alpha artifacts as
  `JKXR-Diorama-MR-0.1.0-alpha.1.apk` and
  `JKXR-Diorama-MR-0.1.0-alpha.1-Installer.exe`, retaining Android version
  code `93`.
- Added an explicit public-release signing path that requires an external
  Galatea keystore and refuses the inherited development keystore.
- Restricted the portable Android build to Gradle-compatible Java 17 through
  21 runtimes and isolated its cache by Java version.
- Diorama MR now starts each app launch at the minimum miniature scale while
  keeping the avatar at the standard physical distance; scale adjustments are
  preserved through loads, respawns, and level transitions within the session.

- Made Android and installer build scripts portable across drive letters and
  Windows user profiles by automatically discovering Java, Gradle, the Android
  SDK, and the sibling artifacts directory.
- Assigned the standalone Android package ID
  `com.galateainteractive.jkxrdioramamr` and isolated game data under
  `/sdcard/JKXR-Diorama-MR` so Diorama MR can coexist with upstream JKXR.
- Set the first alpha version to `0.1.0-alpha.1`.
- Moved the mode selector from Difficulty to a dedicated **Diorama / VR** setup
  page and added mode-aware control titles and direct guide buttons.
- Lightsaber attacks in Diorama MR use avatar animation and collision instead
  of tracked-hand velocity.
- Grips are reserved for diorama manipulation in Diorama MR.
- The dominant trigger becomes Use while an interactive target is available.
- Swapped the Diorama MR B/X roles: B now opens pause on tap or the weapon
  selector on hold, while X provides immediate alternate attack and saber
  throw. Immersive VR controls remain unchanged.

### Fixed

- Direction drift after deaths, save loads, map changes, and returning from VR.
- Saber collision and alternate saber throw behavior in the miniature view.
- Force targeting and radial-menu visibility in the external camera.
- Missing foliage, effects, doors, and enemies when the headset was far from
  the player character.
- Multiple scripted panel and bomb interactions.
- A save-load crash involving an NPC bowcaster path.
- Grey or fog-tinted passthrough caused by non-black transparent pixels.
