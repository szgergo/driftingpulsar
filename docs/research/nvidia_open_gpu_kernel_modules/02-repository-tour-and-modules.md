# 02 — Repository Tour and the Five Modules

> **Reading order:** After `01-why-gsp-enabled-opening.md`. This file is the structural map of the codebase you'll reference from files `03`–`08`.

All citations pinned to commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## Top-level layout

```
open-gpu-kernel-modules/
├── README.md                  ← supported GPUs, build instructions, GSP mandate
├── COPYING / LICENSE          ← dual MIT + GPLv2
├── kernel-open/               ← Linux-specific glue, recompiled per kernel
│   ├── Kbuild, Makefile       ← top-level build glue
│   ├── conftest.sh            ← the ~208 KB kernel-API probe script
│   ├── conftest/              ← generated NV_*_PRESENT headers land here
│   ├── common/inc/            ← shared headers across modules
│   │   ├── nv-ioctl-numbers.h ← Linux ioctl numbers (NV_ESC_CHECK_VERSION_STR …)
│   │   └── nv-chardev-numbers.h ← character major/minor numbers
│   ├── nvidia/                ← nvidia.ko Linux glue (nv.c, nv-pci.c, nv-reg.h …)
│   ├── nvidia-uvm/            ← nvidia-uvm.ko (HMM, page faults)
│   ├── nvidia-modeset/        ← nvidia-modeset.ko (NVKMS adapter)
│   ├── nvidia-drm/            ← nvidia-drm.ko (DRM/KMS bridge)
│   └── nvidia-peermem/        ← nvidia-peermem.ko (GPUDirect RDMA)
└── src/                       ← OS-agnostic core ("portable" RM/NVKMS)
    ├── nvidia/                ← Resource Manager (compiled to nv-kernel.o_binary)
    │   ├── arch/nvalloc/unix/src/escape.c   ← RmIoctl dispatcher
    │   ├── arch/nvalloc/unix/include/nv_escape.h  ← RM escape codes (0x27..0x5F)
    │   └── src/kernel/gpu/gsp/              ← GSP boot, RPC, message queue
    │       ├── kernel_gsp.c                 ← _kgspRpcSendMessage, _kgspRpcRecvPoll
    │       └── message_queue_cpu.c          ← GspMsgQueueSendCommand, queue sizing
    ├── nvidia-modeset/        ← NVKMS portable core (→ nv-modeset-kernel.o_binary)
    ├── common/                ← shared SDK headers, ctrl/* command IDs, classes
    └── ...
```

## What "open" actually means in this layout

- **`kernel-open/`** is the only part that needs Linux kernel headers. This is the directory whose name gives the repo its identity.
- **`src/`** is also open-source under the same dual MIT + GPLv2 license, but is labeled "OS-agnostic" because it has no Linux dependencies and is shared with NVIDIA's drivers for other operating systems.
- **`kernel-open/Kbuild`** (~line 55-57) loops over each module's `*.Kbuild` fragment and adds them to `obj-m`. Around L130-210 it sets up the `conftest.sh` machinery as a "prepare" step that runs *before* any module source is compiled. See `08-build-system-and-conftest.md` for details.
- **`nv-kernel.o_binary`** is a precompiled blob inside the source tree (despite the name — it is built from the open `src/nvidia/` sources, not opaque). The portable `src/nvidia/` C code compiles to `nv-kernel.o`, which is then symlinked as `kernel-open/nvidia/nv-kernel.o_binary`. `kernel-open/nvidia/nvidia.Kbuild` consumes it as a pre-built object. This is why the README tells you to build `src/nvidia/` first and `kernel-open/` second.

---

## The five (almost six) modules

| `.ko` file | Lives in | Has portable core? | Job in one line |
|---|---|---|---|
| `nvidia.ko` | `kernel-open/nvidia/` + `src/nvidia/` | **yes** (`nv-kernel.o_binary`) | Core PCI driver, RM client, GSP RPC, `/dev/nvidiactl` + `/dev/nvidia0..N` |
| `nvidia-uvm.ko` | `kernel-open/nvidia-uvm/` | no | Unified Virtual Memory: page faults, migration, HMM, `/dev/nvidia-uvm` |
| `nvidia-modeset.ko` | `kernel-open/nvidia-modeset/` + `src/nvidia-modeset/` | **yes** (`nv-modeset-kernel.o_binary`) | NVKMS — display modesetting, hotplug, EDID, `/dev/nvidia-modeset` |
| `nvidia-drm.ko` | `kernel-open/nvidia-drm/` | no | Bridges NVKMS to Linux's standard DRM/KMS subsystem for Wayland/X |
| `nvidia-peermem.ko` | `kernel-open/nvidia-peermem/` | no | Exposes GPU memory to Mellanox InfiniBand for GPUDirect RDMA |

A would-be sixth module, **`nvidia-vgpu-vfio`**, is referenced by a wildcard in `kernel-open/Makefile` around line 95 but its directory does not exist in this open tree — it is part of the enterprise vGPU stack and is not shipped open.

The README at L165-177 describes the relationship with **Nouveau**, the upstream reverse-engineered NVIDIA driver: Nouveau is gradually adopting NVIDIA's GSP firmware itself (since kernel 6.7), but this open-gpu-kernel-modules repo is independent and provides full functionality including CUDA.

---

## Character device numbers

From [`kernel-open/common/inc/nv-chardev-numbers.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/common/inc/nv-chardev-numbers.h):

| Device node | Major | Minor | Owned by |
|---|---|---|---|
| `/dev/nvidia0`, `/dev/nvidia1`, … `/dev/nvidia247` | 195 | 0–247 | `nvidia.ko` (one per physical GPU) |
| `/dev/nvidia-modeset` | 195 | 254 | `nvidia-modeset.ko` |
| `/dev/nvidiactl` | 195 | 255 | `nvidia.ko` (GPU-agnostic control) |
| `/dev/nvidia-uvm` | **dynamic** | n/a | `nvidia-uvm.ko` (UVM allocates its own major at module load) |

Major 195 is the historical NVIDIA major number, registered statically; UVM was added later and uses a dynamically allocated major instead.

---

## How the modules relate at runtime

```
                      userspace (libcuda.so, X server, Wayland)
                         │            │            │
                /dev/nvidiactl  /dev/nvidia0  /dev/nvidia-uvm
                         │            │            │
              ┌──────────┴────────────┘            │
              │                                    │
        ┌─────▼────────┐                  ┌────────▼────────┐
        │  nvidia.ko   │  EXPORT_SYMBOL   │ nvidia-uvm.ko   │
        │  (core RM    │◄─────────────────│ (calls into RM  │
        │   + GSP RPC) │                  │  for channels)  │
        └──────┬───────┘                  └─────────────────┘
               │ EXPORT_SYMBOL(nv_kapi…)
               ▼
        ┌──────────────┐    EXPORT_SYMBOL(nvKmsKapiGetFunctionsTable)
        │ nvidia-      │◄───────────────────────────────┐
        │ modeset.ko   │                                │
        └──────────────┘                          ┌─────┴────────┐
                                                  │ nvidia-drm.ko│
                                                  └──────────────┘

        ┌──────────────────┐
        │ nvidia-peermem.ko│  (depends on Mellanox ib_core + nvidia.ko)
        └──────────────────┘
```

Module load order: `nvidia.ko` first (it is the trunk). `nvidia-uvm.ko`, `nvidia-modeset.ko`, and `nvidia-peermem.ko` depend on it. `nvidia-drm.ko` depends on `nvidia-modeset.ko` and (transitively) `nvidia.ko`. `modprobe` resolves this via the symbol references baked into each `.ko`.

---

## Why two layers per module (kernel-open + src)?

NVIDIA wants *one* portable codebase across Linux, FreeBSD, Solaris, Windows, and their own embedded OSes. The trick is to keep all OS-specific assumptions on one side of an interface:

- Functions that need `struct file *`, `request_irq`, `pci_*`, `kmalloc`, `copy_from_user`, `vmalloc_to_page`, etc. live in `kernel-open/`.
- Functions that just need "give me some memory", "ring this register", "schedule this completion" live in `src/` and call into a per-OS function table (`nv_*` glue functions) that `kernel-open/` implements.

This is the same pattern as a portability shim layer in any large C codebase (e.g. APR for Apache, or Java's `os::` layer in HotSpot). It is why `nvidia.ko` and `nvidia-modeset.ko` have both halves but the more Linux-specific modules (`nvidia-uvm`, `nvidia-drm`, `nvidia-peermem`) do not.

---

## Cross-references

- File-by-file walkthrough of `nvidia.ko`'s load lifecycle: `03-nvidia-ko-lifecycle.md`.
- What's actually inside each satellite module: `05-satellite-modules.md`.
- How the two-phase build chains these together: `08-build-system-and-conftest.md`.
