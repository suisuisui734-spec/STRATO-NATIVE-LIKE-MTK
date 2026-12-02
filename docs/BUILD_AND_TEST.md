# Build and Test Plan

## Current state

The repository pins upstream Strato as a submodule at `vendor/strato`. No modified APK has been built or tested by this repository yet.

## 1. Initialize source

```bash
git clone --recurse-submodules https://github.com/suisuisui734-spec/STRATO-NATIVE-LIKE-MTK.git
cd STRATO-NATIVE-LIKE-MTK
git submodule status
```

The expected Strato revision is recorded in the submodule pointer. Do not update it casually; baseline changes must be reviewed.

## 2. Establish upstream build environment

Follow the pinned source's own `BUILDING.md`. Record:
- Android Studio version;
- Gradle wrapper version;
- Android Gradle Plugin version;
- NDK and CMake versions;
- JDK version;
- required submodules and symlink behavior.

Do not guess or silently upgrade toolchain versions. First reproduce the upstream build unchanged.

## 3. Baseline validation

Before any optimization:
1. Build the unmodified pinned source in a clean environment.
2. Record build logs and artifact SHA-256.
3. Install on the target device.
4. Verify cold start, library navigation, game launch, rendering, audio, input, pause/resume, and clean exit.
5. Record crashes and logcat output.

## 4. Target device inventory

Record from the actual phone:
- exact model and Android build;
- SoC and GPU name;
- Vulkan API version, driver version, extensions, and format support;
- available RAM and memory pressure;
- display refresh rate and resolution;
- thermal state before and during testing.

## 5. Patch workflow

- Keep each patch focused on one bottleneck.
- Build and run regression tests after each patch.
- Compare against the same unmodified baseline.
- Revert any change that breaks rendering correctness, compatibility, or sustained stability.
- Do not package game ROMs, firmware, or encryption keys.

## 6. Release gate

An APK can be called a test build only after successful compilation and installation. A performance release additionally requires repeatable benchmark evidence and a documented compatibility test set.