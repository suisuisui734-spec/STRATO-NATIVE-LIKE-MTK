# ARM64 CPU Feature Detection & Compiler Flags Audit

Audit date: 2026-12-03
Upstream repository: https://github.com/strato-emu/strato
Pinned upstream revision: `ae1566a48285816a87e81d4aeb40bd2f4e56e60b`

## Scope and method

This audit inspects the pinned upstream Android Gradle configuration and native CMake configuration, then searches the indexed native source for common runtime CPU-feature detection mechanisms and optional ARM architecture flags. It is a source/configuration audit only: no NDK build, ELF disassembly, runtime feature dump, or device test was performed.

## Findings

### 1. ABI target

From `app/build.gradle`:

- The only configured native ABI filter is `arm64-v8a`.
- The app uses NDK `26.1.10909125` and CMake `3.22.1+`.
- The app's Android minSdk is 29.

This selects a 64-bit ARM Android binary. It does not by itself identify the exact optional CPU extensions exposed by the user's device.

### 2. Compiler flags

From `app/CMakeLists.txt`:

- C++ language standard: C++20.
- Common C++ flags include `-fno-strict-aliasing`, `-Wno-unused-command-line-argument`, and `-fwrapv`.
- Release flags are explicitly set to `-Ofast -flto=full -fno-stack-protector -DNDEBUG`.
- The file does not explicitly set `-march`, `-mcpu`, `-mtune`, `-mfpu`, or an ARM crypto/SVE extension flag for the `skyline` target.
- Debug and RelWithDebInfo flags are reassigned later in the file; the later assignments take precedence over the earlier assignments in this CMake file.

Assessment:
- No explicit request to compile the entire application for a particular Cortex core or optional ARM extension was found in this CMake file.
- The Android NDK toolchain and `arm64-v8a` ABI therefore determine the baseline target unless a dependency or another build layer adds flags.
- Do not infer the final machine instructions from CMake text alone. The actual compile command and resulting shared library must be inspected to prove the effective target and emitted instructions.

### 3. Runtime CPU feature detection

Searches of the pinned source for common feature-detection mechanisms did not identify a runtime CPU capability gate in the inspected/indexed native code, including:

- `getauxval()`, `AT_HWCAP`, `HWCAP_*`
- `cpu_features`, `android_getCpuFamily()`
- `__ARM_FEATURE_*` feature dispatch

This is a bounded source-search finding, not proof that no detection exists in every vendored dependency or generated source file. The main NCE and loader paths inspected in the prior audit also did not show a CPU-feature-based backend selection.

The code does contain AArch64 system-register and assembly operations, including TLS register access and counter-register handling. These are architecture/runtime assumptions, not a general optional-extension detector.

### 4. Optimization flags and correctness

`-Ofast` enables aggressive optimizations beyond ordinary `-O3`, including relaxed floating-point assumptions. This is not automatically a CPU-feature problem, but it can change floating-point behavior and should be tested against a correctness baseline.

`-flto=full` enables link-time optimization. It may improve or worsen runtime and build characteristics depending on the project and toolchain; it is not evidence of a performance gain by itself.

No benchmark evidence in this audit proves that `-Ofast` or LTO improves frame pacing or game compatibility on the MediaTek target.

## Risk assessment for the MediaTek target

| Item | Finding | Risk / action |
|---|---|---|
| ABI | `arm64-v8a` only | Correct 64-bit Android ABI; confirm actual device ABI at runtime |
| Explicit CPU tuning | No `-mcpu` / `-march` found in app CMake | Good starting point for a generic build; inspect effective NDK command lines |
| Optional extensions | No explicit crypto/SVE flags found in app CMake | Check dependencies and final ELF before concluding no optional instructions are emitted |
| Runtime feature gate | No common HWCAP-based gate identified in searched source | Add diagnostic reporting and runtime dispatch only if an optional optimized path is introduced |
| NCE | Direct AArch64 execution path from prior audit | Requires compatible host ISA and correct handling of guest instructions |
| Release optimization | `-Ofast`, full LTO | Run correctness and stability comparisons against `-O3` |
| Device result | No build or phone test | Not measured |

## Recommended engineering changes — do not blindly tune yet

1. Keep the default `arm64-v8a` baseline for the first reproducible build. Do not force `-mcpu=cortex-a76`, `-mcpu=cortex-a55`, `-march=native`, crypto extensions, or SVE globally.
2. Capture the actual CMake compile and link commands from a clean NDK build. Verify the target triple, API level, inherited flags, and any flags added by third-party subprojects.
3. Inspect the resulting `libskyline.so` with LLVM tools (for example, `llvm-readelf` and `llvm-objdump`) to verify ELF machine/ABI and inspect suspicious optional instructions in hot paths.
4. Add a non-invasive startup diagnostic that records supported ABI, CPU model/implementer/part where available, and Android/Linux HWCAP feature bits. Treat missing information as unknown, not as supported.
5. If a future optimized kernel uses optional instructions, isolate it behind runtime feature detection and retain a baseline implementation. Dispatch must consider every CPU core on which the thread may run, not just the fastest core.
6. Compare `-O3` and `-Ofast` builds using the same test set. Check shader correctness, CPU correctness tests, crashes, frame-time variance, and sustained thermal behavior—not only average FPS.
7. Keep LTO as a separately measurable build option until clean reproducible builds and device tests confirm its value.

## Conclusion

The pinned app is built for `arm64-v8a`. The app-level CMake file does not explicitly force a Cortex core or optional ARM extension, and the source search did not find a common runtime HWCAP feature-dispatch path. The release build does use aggressive `-Ofast` and full LTO flags.

**Current recommendation:** preserve the generic ARM64 baseline, collect the effective NDK compile commands and final ELF evidence, then add runtime CPU diagnostics. Do not add device-specific CPU flags until the exact feature set and per-core compatibility are verified on the target phone.

## Source links

- [Pinned app Gradle configuration](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/build.gradle)
- [Pinned native CMake configuration](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/CMakeLists.txt)
- [NCE implementation](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/nce.cpp)
- [NCE guest assembly](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/nce/guest.S)
