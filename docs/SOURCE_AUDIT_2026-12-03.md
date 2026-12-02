# Source Audit — Pinned Strato Baseline

Audit date: 2026-12-03
Upstream repository: https://github.com/strato-emu/strato
Pinned revision: `ae1566a48285816a87e81d4aeb40bd2f4e56e60b`

## Verification

- The upstream repository is reachable and the pinned commit resolves.
- The pinned commit is dated 2024-04-28 and its message is "Fix accidental recursion with trap handling".
- The upstream Android app module is configured for `arm64-v8a`.
- This audit reads source/configuration files at the pinned revision. It does not establish a successful local build or device compatibility.

## Build configuration observed

From upstream `build.gradle` and `app/build.gradle`:

- Android Gradle Plugin: 8.2.1
- Kotlin: 1.9.22
- Java bytecode target: Java 17
- compileSdk: 34
- minSdk: 29
- targetSdk: 33
- NDK: 26.1.10909125
- CMake: 3.22.1+
- Native ABI filter: `arm64-v8a`
- Native C++ standard: C++20 (from `app/CMakeLists.txt`)

The upstream build guide requires Android Studio, a recursive clone, and the exact NDK/CMake versions declared by the app module.

## Native architecture observations

From `app/CMakeLists.txt`:

- The native shared library target is named `skyline`.
- JNI entry points include `driver_jni.cpp`, `emu_jni.cpp`, and `loader_jni.cpp`.
- The native source list includes `skyline/nce.cpp` and assembly source `skyline/nce/guest.S`. This is a concrete native-code execution path in the source tree; it is not evidence that every title or CPU path is compatible or faster on the target phone.
- Vulkan headers and Vulkan-Hpp are included, with Android Vulkan platform definitions.
- Vulkan Memory Allocator is built into the native project.
- Shader compiler and audio core are built as subdirectories; the shader compiler is described by upstream as based on yuzu's shader compiler.
- The CMake project also includes `libraries/adrenotools`. This warrants a targeted audit: do not assume that every helper or optimization in this dependency is usable on Mali. Any Adreno-specific path must be gated by runtime GPU/vendor capability checks and must have a safe generic Vulkan fallback.

## MediaTek / Mali implications

No Mali-specific performance result can be inferred from these configuration files. Before any tuning patch:

1. Read the actual GPU vendor/device ID, Vulkan API version, extensions, limits, and driver version on the target device.
2. Search the native source for Adreno-only extensions, vendor IDs, and adrenotools calls; verify they are optional and not on the required Mali path.
3. Trace NCE selection and fallback behavior on ARM64; do not force an execution mode based only on the chipset name.
4. Profile shader compilation, pipeline cache hits, GPU synchronization, memory allocation, and frame-time variance.
5. Keep a reproducible upstream baseline and compare every patch using identical game, settings, and thermal conditions.

## Findings and status

| Area | Finding | Status |
|---|---|---|
| Upstream pin | Exact commit exists | Verified |
| Android build config | ARM64-only, minSdk 29, NDK/CMake versions identified | Source-audited; not built here |
| CPU execution | NCE-related native source is present | Needs deeper code-path audit |
| Vulkan | Android Vulkan headers/Hpp and VMA are included | Needs runtime Mali validation |
| Adreno-specific dependency | adrenotools is included in CMake | Needs call-site and fallback audit |
| Shader pipeline | shader compiler subproject is included | Needs profiling |
| Target-device performance | No device benchmark available | Not measured |
| APK | No APK produced | Not built |

## Next audit targets

- Trace all `adrenotools` call sites and classify vendor guards.
- Inspect NCE implementation and CPU feature detection/fallback.
- Inspect Vulkan device selection and extension negotiation.
- Inspect shader cache and pipeline cache lifecycle.
- Only after the above, prepare isolated Mali-safe patches and a repeatable build/benchmark workflow.
