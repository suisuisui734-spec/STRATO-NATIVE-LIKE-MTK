# STRATO Native-Like MTK

An experimental Android Nintendo Switch-emulation research fork focused on evaluating performance, compatibility, and sustained frame pacing on MediaTek devices with Mali GPUs.

> **Status: foundation / audit stage.** This repository is not yet a modified or build-verified APK. The upstream Strato source is pinned as a Git submodule; no performance improvement is claimed until it is measured on-device.

## Upstream source

- Upstream project: [strato-emu/strato](https://github.com/strato-emu/strato)
- Imported as: `vendor/strato` Git submodule
- Pinned upstream revision: `ae1566a48285816a87e81d4aeb40bd2f4e56e60b` (28 April 2024)
- Upstream describes Strato as an experimental ARMv8 Android emulator, a continuation of Skyline. Its shader compiler is a fork of yuzu's shader compiler with Strato-specific changes.
- The upstream project is licensed under GPL-3.0-or-later. See `vendor/strato/LICENSE.md` after initializing the submodule.

The source is kept as a submodule rather than copied or mixed with unrelated emulator forks. This preserves upstream history and makes the exact baseline explicit.

## Target

Initial device target: **Infinix Hot 50 4G / MediaTek Helio G100 / Mali GPU**.

The exact GPU model, Vulkan API version, supported extensions, memory budget, and driver behavior must be read from the actual device at runtime. Do not assume Adreno-only paths or force unsupported Vulkan features.

## Engineering priorities

1. Reproducible baseline build and startup test.
2. Device capability detection and Vulkan/Mali compatibility audit.
3. CPU execution backend audit (do not assume a particular JIT implementation before inspecting source).
4. GPU command submission, synchronization, and shader pipeline profiling.
5. Memory allocation and cache-budget profiling.
6. Frame-time consistency and thermal-sustained testing.
7. Small, isolated patches with before/after benchmarks.

See:
- [Architecture audit plan](docs/ARCHITECTURE_AUDIT.md)
- [Pinned source audit (2026-12-03)](docs/SOURCE_AUDIT_2026-12-03.md)
- [NCE / ARM64 CPU audit (2026-12-03)](docs/NCE_ARM64_AUDIT_2026-12-03.md)
- [ARM64 CPU features and compiler flags audit (2026-12-03)](docs/ARM64_CPU_FEATURES_AND_FLAGS_AUDIT_2026-12-03.md)
- [Build and test plan](docs/BUILD_AND_TEST.md)
- [Benchmark protocol](docs/BENCHMARK_PROTOCOL.md)

## Clone

Clone this repository and its pinned upstream source:

```bash
git clone --recurse-submodules https://github.com/suisuisui734-spec/STRATO-NATIVE-LIKE-MTK.git
cd STRATO-NATIVE-LIKE-MTK
git submodule status
```

If already cloned without submodules:

```bash
git submodule update --init --recursive
```

Follow the upstream [BUILDING.md](https://github.com/strato-emu/strato/blob/master/BUILDING.md) for its original build requirements. The Android project has not yet been adapted or validated for the target device.

## Project rules

- Keep Strato as the only code base; Skyline is historical reference material and Lemon is a benchmark comparator, not code to merge wholesale.
- Preserve upstream copyright notices, license files, and required source-distribution obligations.
- Do not bundle copyrighted game files, firmware, or keys. Users must supply legally obtained material themselves.
- Never advertise a patch as faster until repeatable device measurements support the claim.
- Prefer correctness and compatibility over unsafe clock forcing or unsupported driver workarounds.

## Disclaimer

Nintendo Switch is a trademark of Nintendo Co., Ltd. This is an independent community research project and is not affiliated with or endorsed by Nintendo.