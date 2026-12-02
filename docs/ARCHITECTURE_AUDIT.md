# Architecture Audit Plan

## Purpose

Establish what the pinned Strato revision actually implements before proposing performance patches. This is an audit checklist, not a claim that these optimizations already exist.

## 1. Android integration

- Identify application entry points, JNI boundaries, native library loading, and ABI filters.
- Record min/target SDK, NDK, CMake, Gradle, and compiler versions from the source.
- Verify 64-bit ARM build configuration and packaged native dependencies.
- Identify Android permissions, storage access, and lifecycle handling relevant to long sessions.

## 2. CPU execution

- Trace guest CPU execution from the emulation scheduler to the ARM host backend.
- Identify the actual interpreter/JIT/dynamic-code-generation implementation and its version.
- Confirm host feature detection and fallback paths; do not assume Dynarmic is present until verified.
- Profile hot blocks, dispatch overhead, synchronization, code-cache pressure, and invalidation.
- Preserve guest-visible CPU semantics and exception behavior.

## 3. GPU and Vulkan

- Trace guest GPU commands through the renderer to Vulkan submission.
- Record required Vulkan version, extensions, formats, queue requirements, and synchronization primitives.
- Query the target phone at runtime; Mali model and driver capabilities must be measured, not inferred from chipset branding.
- Inspect texture format conversion, descriptor management, pipeline creation, barriers, render-pass behavior, and CPU/GPU synchronization.
- Do not force Adreno-specific extensions or unsupported Mali features.

## 4. Shader pipeline

- Identify shader compiler source, upstream provenance, cache format, and cache invalidation rules.
- Measure cold-cache compilation stalls separately from warm-cache frame time.
- Evaluate asynchronous compilation only where correctness and synchronization are preserved.
- Keep cache size bounded and handle driver/version changes safely.

## 5. Memory

- Map guest memory, host mappings, GPU resources, staging buffers, and caches.
- Measure peak resident memory, allocation count, fragmentation, and allocation failures.
- Add bounded cache policies only after identifying actual memory pressure.
- Test lifecycle transitions and repeated game launches for leaks.

## 6. Mali-specific validation

- Capture device-reported GPU name, Vulkan vendor/device IDs, driver version, API version, and extensions.
- Verify formats and features individually.
- Test rendering correctness before performance tuning.
- Compare driver behavior under sustained load and thermal throttling.

## 7. Patch acceptance criteria

Every optimization must include:
- the identified bottleneck and profiling evidence;
- a small, reviewable code change;
- correctness/compatibility checks;
- repeatable before/after measurements;
- device, OS, driver, game build, settings, and test duration;
- rollback path if stability or correctness regresses.

No percentage improvement is assumed in advance.