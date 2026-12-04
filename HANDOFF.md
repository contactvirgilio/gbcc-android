# Handoff notes

Last updated: 4 December 2026

This fork of GBCC Android was brought up to date for current Android versions,
then optimised. This file covers what changed, what is still open, and what to
check before releasing.

## Current state

- `master` has all the work below. It builds on GitHub Actions and runs on a
  real phone (tested by the owner on one device).
- Only debug builds have been tested on a device. The release build compiles
  in CI but has not been installed.

| Setting | Value |
| --- | --- |
| Target SDK | 36 (Android 16), required by Google Play from 31 Aug 2026 |
| Compile SDK | 37 |
| Minimum SDK | 23 (Android 6.0) |
| Android Gradle Plugin | 9.4.0, with built-in Kotlin |
| Gradle | 9.6.0 |
| NDK | r28 (28.2.13676358) |
| JDK (CI) | 21 |
| App version | beta41 (versionCode 41) |

## Building

```sh
./gradlew build
```

No submodules are needed any more: the emulator core is part of this repo (see
below). CI runs on every push:

- **Android CI** (`.github/workflows/android.yml`) builds and lints. If the
  build fails, the Gradle error is posted as an annotation on the run, and the
  full log is uploaded as the `build-log` artifact.
- **Build APK** (`.github/workflows/build-apk.yml`) uploads the universal debug
  APK as the `gbcc` artifact (master and `actions` branches only).

## Android 16 port

- **SDK and toolchain** updated as in the table above. Four `gradle.properties`
  flags that AGP 9 removed were dropped. AndroidX, CameraX and Material
  dependencies were updated; current versions require API 23, so Android 5.x
  is no longer supported.
- **16 KB pages:** NDK r28 builds page-aligned native libraries, which newer
  devices require.
- **ABI splits** are limited to armeabi-v7a, arm64-v8a, x86 and x86_64. The old
  armeabi and mips targets are not supported by NDK r28. A universal APK is
  still produced.
- **Edge-to-edge:** from Android 15 every activity draws behind the system
  bars. `BaseActivity` pads content for the system bars and display cutout.
  `GLActivity` and `ArrangeActivity` set `handlesWindowInsets = true` and stay
  full screen.
- **Large screens:** the manifest declares `android:appCategory="game"`, which
  keeps the orientation lock on tablets and foldables on Android 16.
- **Controller Back key:** gamepads can send `KEYCODE_BACK`, which players may
  map to an emulator button. Predictive back would swallow it, so
  `GLActivity`, `RemapActivity` and `AdditionalMappingsActivity` set
  `android:enableOnBackInvokedCallback="false"`.
- **Code fixes for the newer SDK:** nullability fixes in `CircularReveal.kt`
  and the printer image export in `GLActivity.kt`; the orientation preference
  now maps to named constants via `BaseActivity.orientationFromPreference()`,
  falling back to "unspecified" for bad values.

## Emulator core

The core used to be a git submodule pointing at
[philj56/gbcc](https://github.com/philj56/gbcc). It is now copied into
`app/libs/gbcc` (upstream commit `dd42b9b`, 5 Nov 2022), so it can be changed
here. `app/libs/gbcc/VENDORED.md` records the origin; changes since then are in
this repo's git history.

## Optimisations (commit b2ed2f7)

1. **Rendering** (`window.c`): framebuffer textures are reallocated only when
   the screen size changes, and shader uniform locations are looked up once.
2. **Interrupt checks** (`cpu.c`): IE and IF are read directly each cycle
   instead of through the full memory map.
3. **Save tracking** (`memory.c`, `gbcc.c`): save RAM writes no longer call
   `time()`; the emulation loop timestamps them when it checks for autosave.
4. **Audio hand-off** (`audio_platform/opensl.c`): buffer indices shared with
   the audio callback thread are accessed atomically, and the emulation thread
   stops waiting on audio when quitting.
5. **Speed sync** (`apu.c`, `openal.c`): uses `CLOCK_MONOTONIC`, so clock
   adjustments can't stall or speed up the game.
6. **Build flags** (`app/src/main/cpp/CMakeLists.txt`): optimised builds omit
   frame pointers; debug builds keep them.

## Open issue: one unexplained freeze

The first debug build of the port showed Android's "isn't responding" dialog
once, during play (with and without the in-game menu open). The original app
never did this on the same phone. It could not be reproduced afterwards, even
with a watchdog build that recorded the main thread's state, so the cause is
unknown.

Best suspect: the unsynchronised audio buffer hand-off in `opensl.c`, which a
newer compiler could optimise into a hang. Optimisation 4 fixes that, but this
is not confirmed as the cause. If the freeze returns, the diagnostics are in
commit `99030d7` (reverted in `0b9f847`) and can be brought back.

## Not yet done

- **Predictive back:** switched off on three screens rather than supported.
  Supporting it means handling the controller Back key some other way.
- **Release build testing:** install and play a release build. R8 removes and
  renames more code than debug builds do, so check that anything the native
  code calls back into in Kotlin still works.
- **Profile-guided build:** the CMake file explains how to enable it. It needs
  a profile recorded by playing on a real device, and typically gives 10–20%.
- **Faster memory access:** replace the range checks in `memory.c` with a
  lookup table. Largest remaining speed gain, but it touches the most
  sensitive code and needs careful game testing.
- **App-side polling:** `GLActivity` checks emulator state 100 times a second
  on the main thread; 20–30 would do.
- **Colour conversion:** `window.c` reorders colour channels on the CPU every
  frame; the GPU could do it.
- **Save states in Export:** export only includes `.sav` files, and imported
  `.s1`–`.s9` files land in the games folder instead of the saves folder.
- **Leftover branches:** `android-16-port` and `core-optimizations` are merged
  and can be deleted.
- **README:** still describes the original project (Play Store link,
  recursive clone).
