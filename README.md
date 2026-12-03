# STRATO NATIVE-LIKE MTK

An independent Android Nintendo Switch emulator project based on the pinned Strato source, with a dedicated identity and a MediaTek/Mali-focused engineering target.

## Project identity

- Project: **STRATO NATIVE-LIKE MTK**
- Android application branding and package identity are maintained by this repository.
- Target for initial compatibility work: Infinix Hot 50 4G / MediaTek Helio G100 / Mali GPU.
- Primary codebase: Strato only. Other emulator projects are not merged into this source tree.

## Source provenance

The source-import workflow places the pinned Strato source and its initialized dependency submodules directly in the root of branch `main`; it does not leave Strato as `vendor/strato` or as a Git submodule.

- Upstream: https://github.com/strato-emu/strato
- Imported revision: `ae1566a48285816a87e81d4aeb40bd2f4e56e60b`
- Upstream license: GPL-3.0-or-later; see [LICENSE-STRATO-GPL-3.0.md](LICENSE-STRATO-GPL-3.0.md).
- Upstream build instructions: [UPSTREAM-BUILDING.md](UPSTREAM-BUILDING.md).

The import retains upstream source notices and licenses. Project-specific changes must remain distinguishable from upstream code.

## Build

The Android ARM64 build workflow compiles from the repository root using Java 17, Android SDK 34, NDK 26.1.10909125, and CMake 3.22.1.

Run the **Import Strato source into main** workflow from GitHub Actions to refresh the pinned upstream source. A successful import pushes the source into `main`, which triggers the Android APK build workflow.

## Engineering direction

1. Preserve a reproducible upstream baseline and build.
2. Establish app name, launcher icon, package identity, and in-app branding for this project.
3. Detect actual device CPU and Vulkan capabilities at runtime.
4. Profile Mali/Vulkan compatibility, shader compilation, memory behavior, and frame pacing.
5. Make isolated MediaTek-specific changes only when source inspection and device measurements justify them.

No performance gain or target-device compatibility is claimed without real-device testing.

## Legal and safety notes

Do not include copyrighted game files, firmware, or keys. Users must provide legally obtained files themselves. Preserve GPL source-distribution obligations for covered code.

Nintendo Switch is a trademark of Nintendo Co., Ltd. This independent project is not affiliated with or endorsed by Nintendo.
