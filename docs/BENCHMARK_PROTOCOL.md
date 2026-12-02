# Benchmark Protocol

## Goal

Compare the unmodified pinned Strato baseline with each candidate patch on the same physical device. Avoid synthetic claims such as "90–100% native" without a clearly defined measurement.

## Record for every run

- device model, SoC, GPU, RAM configuration, Android build;
- Vulkan driver/API version and enabled extensions;
- emulator commit and patch identifier;
- game title and exact game version (use user-owned, legally obtained content);
- resolution, accuracy, graphics settings, and cache state;
- ambient/device temperature and battery/charging state;
- test route, duration, and repeat count.

## Measurements

1. Average FPS, where reliable.
2. 1% low and frame-time distribution.
3. CPU and GPU frame time, if instrumentation permits.
4. Shader compilation time and hitch count.
5. Peak memory / resident set size.
6. Crash, hang, visual corruption, and audio/input errors.
7. Sustained performance after thermal stabilization.

## Procedure

- Use the same scene or repeatable route.
- Run at least three comparable trials per configuration.
- Separate cold shader-cache and warm shader-cache tests.
- Keep resolution and all settings identical.
- Avoid charging during comparative thermal runs unless charging is part of the defined test.
- Report median and spread, not only the best run.
- Include failed runs and compatibility regressions.

## Interpretation

A change is beneficial only if it improves the relevant metric without unacceptable regressions in correctness, compatibility, memory use, or sustained stability. Do not convert component-level improvements into a single "native percentage"; emulator performance is workload- and game-dependent.