# NCE / ARM64 CPU Execution Audit

Audit date: 2026-12-03
Upstream: `strato-emu/strato`
Pinned revision: `ae1566a48285816a87e81d4aeb40bd2f4e56e60b`

## Executive summary

The pinned source implements NCE (Native Code Execution): AArch64 guest instructions are loaded into executable memory and run directly on the host ARM64 CPU after selected instructions are patched. This is not a general-purpose CPU interpreter or a Dynarmic-style translated fallback.

**No alternate CPU backend or automatic interpreter fallback was identified in the inspected execution path.** The code handles guest signals such as SIGILL/SIGSEGV as guest-thread faults and unwinds/ends the affected execution; that is fault handling, not a switch to another CPU engine.

This is a source audit only. It is not a build, runtime test, or benchmark on the Infinix Hot 50 4G.

## Evidence from the pinned source

### 1. NCE context and register state

Files:
- `app/src/main/cpp/skyline/nce.h`
- `app/src/main/cpp/skyline/nce/guest.h`
- `app/src/main/cpp/skyline/nce/guest.S`

Observed:
- `ThreadContext` stores guest general-purpose registers, FP/SIMD registers, guest TLS values, host TLS, host stack pointer, and NZCV.
- `SaveCtx` / `LoadCtx` are hand-written AArch64 assembly routines.
- They save/restore X0-X18 and Q0-Q31 plus FPSR, FPCR, and NZCV.
- Guest TLS is virtualized by swapping TPIDR_EL0 and maintaining guest TPIDR_EL0 / TPIDRRO_EL0 in `ThreadContext`.

Implication: NCE is tightly coupled to the AArch64 execution environment and host thread context. It is not an ISA-independent CPU engine.

### 2. Thread entry executes guest code directly

File:
- `app/src/main/cpp/skyline/kernel/types/KThread.cpp`

Observed:
- `KThread::StartThread()` switches TPIDR_EL0 to the emulator's thread context.
- It saves host TLS and host SP, switches SP to the guest stack, loads the guest entry address into LR, places the guest argument and handle into registers, clears remaining GP/SIMD state, then executes `RET` into the guest entry point.
- There is no dispatch to a CPU interpreter in this thread-entry sequence.

Implication: The guest AArch64 code runs natively on the host CPU after loader patching.

### 3. Loader patching path

File:
- `app/src/main/cpp/skyline/loader/loader.cpp`

Observed:
- The loader reads `process->npdm.meta.flags.is64Bit`.
- For 64-bit executables, `needsNcePatching` is set true and `state.nce->GetPatchData()` / `PatchCode()` are used.
- The same 64-bit condition enables symbol hooking.
- 32-bit executables skip NCE patching in this function.

Important qualification: Skipping NCE patching for a 32-bit executable does **not** prove that a usable 32-bit execution backend exists. This path does not show a fallback engine. Support for 32-bit guest binaries must be verified separately; do not advertise it based on this condition alone.

### 4. Instructions patched by NCE

File:
- `app/src/main/cpp/skyline/nce.cpp`

Observed in `GetPatchData()` and `PatchCode()`:
- SVC instructions are redirected to a trampoline and handled by the emulator's SVC handler.
- TPIDR_EL0 and TPIDRRO_EL0 reads/writes are redirected to emulated guest TLS state.
- CNTFRQ_EL0 and CNTPCT_EL0 are virtualized/rescaled to Tegra X1 clock semantics where required.
- When clock rescaling is not required, CNTPCT_EL0 is rewritten to CNTVCT_EL0 because Linux does not allow direct access to the physical counter.
- Other instructions are not generally translated by this patcher; the guest code remains native AArch64.

Implication: This is selective instruction patching around host/guest privileged-state differences, not full dynamic recompilation.

### 5. Fault handling is not a fallback

File:
- `app/src/main/cpp/skyline/nce.cpp`

Observed:
- The NCE signal handler is registered for SIGILL, SIGTRAP, SIGBUS, SIGFPE, SIGSEGV, and SIGINT.
- For non-interrupt guest faults, it logs the signal, stack trace, and CPU register context, then redirects control to the thread's saved context using longjmp.
- No interpreter/JIT handoff is present in this signal handler.

Implication: Unsupported instructions or execution faults can terminate a guest thread/process rather than automatically switching to another CPU backend.

## Compatibility and risk assessment for ARM64 MediaTek

| Area | Source finding | Assessment |
|---|---|---|
| Host ABI | App native ABI filter is `arm64-v8a` | Appropriate ABI for a 64-bit ARM Android device |
| Guest execution | Direct AArch64 execution after patching | Low translation overhead in principle; no measured FPS claim |
| Register context | AArch64 GP + SIMD/FP context saved/restored | Requires correct ABI/context handling |
| Privileged/system registers | Selected SVC/TLS/counter accesses patched | Other unsupported guest system-register behavior may fault |
| 32-bit guest | Loader skips NCE patching when metadata is not 64-bit | No fallback established by inspected code |
| SIGILL / illegal instruction | Logged and unwound through signal path | Not an alternate CPU backend |
| CPU feature detection | No runtime feature gate identified in inspected NCE/loader files | Must audit compiler flags, emitted host instructions, and device features |
| Device-specific performance | No target-device execution data | Not measured |

The MediaTek/Helio label alone is not enough to determine NCE compatibility. The device's actual ARM architecture level and exposed CPU features, Android ABI, kernel behavior, and runtime instruction support must be collected on-device.

## Recommended next engineering steps

1. **Do not add a second CPU engine yet.** First prove the existing NCE path on a reproducible build and inspect its actual runtime behavior.
2. Add a startup diagnostic that records Android ABI, `uname` machine, CPU model/implementer/part where available, and Android-supported CPU feature flags. Do not assume features from the SoC marketing name.
3. Audit the full CMake/compiler configuration for architecture-specific flags such as optional ARM extensions. Ensure the binary does not execute instructions absent on supported target CPUs.
4. Inspect loader handling of 32-bit metadata and explicitly document whether it is unsupported, rejected, or handled elsewhere. Do not silently imply a fallback.
5. Test guest SVC, TLS, counter access, thread switching, and exception recovery with small legally created test binaries before attempting game benchmarks.
6. If broader CPU compatibility is required, evaluate a separate translated backend only as a clearly isolated optional backend, with explicit architecture dispatch and tests. Do not merge another emulator fork wholesale.
7. Keep NCE as the fast path only where host/guest ISA and required CPU features are verified. If no safe fallback exists, fail with a clear compatibility message rather than crashing unexpectedly.

## Audit conclusion

**NCE is a direct AArch64 execution path with selective patching, not a full CPU recompiler. An automatic CPU fallback was not found in the inspected source.** The immediate priority is runtime feature validation and explicit handling/documentation of unsupported guest architectures—not forcing extra CPU optimizations before baseline tests.

## Source links

- [NCE implementation](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/nce.cpp)
- [NCE context definitions](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/nce/guest.h)
- [AArch64 context assembly](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/nce/guest.S)
- [Guest thread entry](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/kernel/types/KThread.cpp)
- [Executable loader patch path](https://github.com/strato-emu/strato/blob/ae1566a48285816a87e81d4aeb40bd2f4e56e60b/app/src/main/cpp/skyline/loader/loader.cpp)
