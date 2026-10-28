# 08 — Build System and `conftest.sh`

> **Reading order:** Independent of files `03`–`07` mechanically, but the *why* of conftest is much clearer if you've already seen the `kernel-open/` vs `src/` split in `02-repository-tour-and-modules.md`.

Pinned commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## Two-phase build

NVIDIA's tree is built in two distinct phases:

### Phase 1 — compile the portable core

```
$ make -C src/nvidia
```

Uses NVIDIA's own (non-kbuild) makefiles. Produces `src/nvidia/_out/Linux_amd64/nv-kernel.o`, which is tens of megabytes of compiled portable Resource Manager. A symlink (or copy) of that object lands at `kernel-open/nvidia/nv-kernel.o_binary`.

The same pattern produces `nv-modeset-kernel.o_binary` from `src/nvidia-modeset/`.

### Phase 2 — compile the Linux glue with kbuild

```
$ make -C kernel-open modules
```

This descends into the Linux kernel's kbuild system using [`kernel-open/Kbuild`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/Kbuild). Kbuild reads each `*.Kbuild` (one per module), compiles the `.c` files under each `kernel-open/<module>/` directory, links the result with the precompiled `nv-kernel.o_binary` (for `nvidia.ko`) or `nv-modeset-kernel.o_binary` (for `nvidia-modeset.ko`), and produces the five `.ko` files.

`kernel-open/Kbuild` around lines 55–57 loops over module fragments:

```makefile
# (abridged shape)
NV_MODULE_BUILD_DIRS := nvidia nvidia-uvm nvidia-modeset nvidia-drm nvidia-peermem
$(foreach _module,$(NV_MODULE_BUILD_DIRS),                              \
    $(eval include $(src)/$(_module)/$(_module).Kbuild))
obj-m += $(NV_MODULE_BUILD_DIRS:%=%/)
```

Around lines 130–210 it sets up `conftest.sh` as a *prepare* step that runs before any module source is compiled, so by the time any `.c` file sees `#include "conftest/headers.h"`, the macros are already generated.

---

## Why `conftest.sh` exists

**The Linux kernel deliberately has no stable in-kernel API.** A symbol that exists in 5.15 might be renamed in 5.17, gain an argument in 6.1, or become a macro in 6.6. The kernel's official `Documentation/process/stable-api-nonsense.rst` is explicit: the internal API will be changed at any time the maintainers think a change is warranted, and out-of-tree modules are on their own to keep up.

Out-of-tree modules — and `nvidia.ko` is the most famous out-of-tree module on Earth — must adapt or stop working with newer kernels.

NVIDIA's adaptation is [`kernel-open/conftest.sh`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/conftest.sh): a roughly 5400-line, ~208 KB shell script invoked by kbuild *before* any `.c` is compiled.

---

## How conftest works

For each kernel feature it cares about, conftest:

1. Writes a tiny C "probe" program to a temp file.
2. Tries to compile it against the *target* kernel's headers (the same headers the modules themselves will be compiled against).
3. Observes whether the compile (or link) succeeds.
4. Emits a `#define NV_*_PRESENT 1` (or `_ABSENT 1`) into the generated header `kernel-open/conftest/headers.h` (and a few other generated headers).

The C sources then guard against API changes with plain `#ifdef`:

```c
#if defined(NV_VM_FAULT_T_PRESENT)
    static vm_fault_t nv_drm_fault(struct vm_fault *vmf)
#else
    static int        nv_drm_fault(struct vm_area_struct *vma, struct vm_fault *vmf)
#endif
```

The same source tree thus compiles cleanly against kernels from ~4.15 through current 6.x.

### The inverted-logic trick for function-existence probes

A clever subtlety: for **function** existence tests, conftest writes a probe that calls the function with *deliberately wrong argument types*.

- If the function exists, the compile **fails** with a type-mismatch error and no `.o` is produced.
- If the function does *not* exist, the compile **also** fails — but with an "undeclared identifier" error and also produces no `.o`.

So both branches produce no `.o`; conftest distinguishes them by **parsing the error text** for the difference. This pattern is documented in inline comments in `conftest.sh` itself.

Why bother with this awkward trick? Because the obvious approach — "compile a probe and check if it succeeds" — fails for symbols that are macros or inlines in some kernel versions but real functions in others. The wrong-arg-types trick correctly classifies all of those cases.

---

## Java analogy

If you've ever written a Spring `@Configuration` that picks an implementation based on `@ConditionalOnClass(SomeOptionalDependency.class)` — discovering at startup whether a class is on the classpath — `conftest.sh` is exactly that, run at build time, against the kernel's "classpath" of header files. It's also closely analogous to GNU Autoconf in the C ecosystem, but specialized for Linux kernel APIs rather than POSIX libc.

---

## The build-time topology

```
                            ┌─────────────────────────────┐
                            │  Phase 1: NVIDIA's makefiles │
                            │  $ make -C src/nvidia        │
                            └──────────────┬──────────────┘
                                           │ produces
                                           ▼
                          src/nvidia/_out/.../nv-kernel.o
                                           │
                                           │ symlink/copy
                                           ▼
                  kernel-open/nvidia/nv-kernel.o_binary
                                           │
   ┌───────────────────────────────────────┴────────────────────────────────────┐
   │                          Phase 2: Linux kbuild                              │
   │  $ make -C kernel-open modules                                              │
   │                                                                             │
   │  1. conftest.sh runs ~5400 probes against target kernel headers             │
   │     → emits kernel-open/conftest/headers.h with NV_*_PRESENT defines         │
   │                                                                             │
   │  2. kbuild compiles each kernel-open/<mod>/*.c with those defines visible    │
   │                                                                             │
   │  3. kbuild links per-module .o files + nv-kernel.o_binary (for nvidia)       │
   │                       + nv-modeset-kernel.o_binary (for nvidia-modeset)      │
   │                                                                             │
   │  4. emits five .ko files: nvidia, nvidia-uvm, nvidia-modeset, nvidia-drm,    │
   │                           nvidia-peermem                                     │
   └─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why this matters for Drifting Pulsar

The conftest pattern is a real-world example of *graceful degradation across a hostile, unstable substrate* — exactly the kind of system property the game can dramatize. A simulated "observer node" that runs against a planetary substrate which silently changes its protocol versions, requiring local probes to discover available capabilities at boot, would have direct grounding in this NVIDIA technique. It's also a strong piece of evidence that real production systems *do* solve "the environment keeps changing under me" with code, not wishful thinking — useful when arguing against game mechanics that pretend the substrate is stable.
