# 05 — The Four Satellite Modules: UVM, modeset, DRM, peermem

> **Reading order:** After `03-nvidia-ko-lifecycle.md`. `nvidia.ko` is the trunk; this file is the four branches that depend on it.

All citations pinned to commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## 1. `nvidia-uvm.ko` — Unified Virtual Memory

**Source:** [`kernel-open/nvidia-uvm/`](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm) — no portable counterpart; the whole module is Linux-specific glue.

**Purpose:** UVM is what makes `cudaMallocManaged()` work. It establishes a single virtual address space that is valid on both the CPU and every GPU in the system. When a page is accessed on a device that doesn't currently hold it, a **page fault** fires, and UVM migrates the page.

**Two key Linux integrations:**

- **HMM (Heterogeneous Memory Management)** — Linux's framework that lets non-CPU devices participate in `mm_struct` page tables. UVM uses `mmu_interval_notifier`s to be told when the kernel changes a page-table entry underneath it. See [`kernel-open/nvidia-uvm/uvm_hmm.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_hmm.c) and the upstream HMM docs.[^hmm]
- **Fault servicing** — when the GPU MMU misses, the GPU writes a fault record into a *fault buffer* (a ring in system memory) and raises an interrupt. UVM's bottom half reads the fault buffer, decides whether to migrate the page, fault it in from disk via the CPU mm, or kill the channel.

**Chardev:** `/dev/nvidia-uvm` with a **dynamic** major number (not 195). Its `file_operations` table is `uvm_fops` in [`kernel-open/nvidia-uvm/uvm.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm.c).

**UVM's own ioctl namespace** is in [`kernel-open/nvidia-uvm/uvm_ioctl.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_ioctl.h):

```c
#define UVM_REGISTER_GPU            UVM_IOCTL_BASE(37)
#define UVM_REGISTER_GPU_VASPACE    UVM_IOCTL_BASE(25)
#define UVM_REGISTER_CHANNEL        UVM_IOCTL_BASE(27)
#define UVM_SET_PREFERRED_LOCATION  UVM_IOCTL_BASE(42)
#define UVM_MIGRATE                 UVM_IOCTL_BASE(51)
#define UVM_FREE                    UVM_IOCTL_BASE(34)
…
```

The `UVM_REGISTER_CHANNEL_PARAMS` struct shows how UVM links to RM via `rmCtrlFd`, `hClient`, and `hChannel`:

```c
typedef struct {
    NvProcessorUuid gpuUuid;
    NvS32           rmCtrlFd;   // fd of /dev/nvidiactl
    NvHandle        hClient;    // RM client handle
    NvHandle        hChannel;   // RM channel handle
    NvU64           base   NV_ALIGN_BYTES(8);
    NvU64           length NV_ALIGN_BYTES(8);
    NV_STATUS       rmStatus;
} UVM_REGISTER_CHANNEL_PARAMS;
```

UVM also participates in the interrupt path. Quoting the comment block from [`kernel-open/nvidia-uvm/uvm_gpu_isr.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_gpu_isr.c):

> "This is called from RM's top-half ISR (see: the `nvidia_isr()` function), and UVM is given a chance to handle the interrupt, before most of the RM."

---

## 2. `nvidia-modeset.ko` — NVKMS

**Source:** [`kernel-open/nvidia-modeset/`](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-modeset) (Linux glue) + `src/nvidia-modeset/` (OS-agnostic core → `nv-modeset-kernel.o_binary`).

**Purpose:** NVKMS is NVIDIA's portable display ("modeset") subsystem. It knows about CRTCs, display heads, DisplayPort and HDMI link training, EDID parsing, HDR, frame-locking, and so on. Most of NVKMS is OS-agnostic; only the thin Linux wrapper in [`kernel-open/nvidia-modeset/nvidia-modeset-linux.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-modeset/nvidia-modeset-linux.c) is in this module.

The Linux side registers `/dev/nvidia-modeset` (chardev major 195, minor 254) and exposes a function table via:

```c
EXPORT_SYMBOL(nvKmsKapiGetFunctionsTable);
```

That export is what `nvidia-drm.ko` consumes — see the next section.

---

## 3. `nvidia-drm.ko` — DRM/KMS bridge

**Source:** [`kernel-open/nvidia-drm/`](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-drm).

**Purpose:** Adapter between NVKMS and Linux's standard **DRM/KMS** subsystem, which is the canonical Linux API for display servers (Wayland compositors, Xorg's modesetting driver, kernel framebuffer console). It registers a `struct drm_driver nv_drm_driver` (in [`nvidia-drm-drv.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-drm/nvidia-drm-drv.c)) that implements the standard DRM callbacks (`mode_set`, `page_flip`, prime/dma-buf import/export, …) and forwards them to NVKMS via the function table exported by `nvidia-modeset.ko`.

Loading `nvidia-drm` with `modeset=1` is what enables modern Wayland support and the in-kernel framebuffer console with NVIDIA cards.

This module is also where you find a particularly clear example of `conftest.sh`-driven portability — see `08-build-system-and-conftest.md` for the `vm_fault_t` signature example.

---

## 4. `nvidia-peermem.ko` — GPUDirect RDMA

**Source:** Single file, [`kernel-open/nvidia-peermem/nvidia-peermem.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-peermem/nvidia-peermem.c).

**Purpose:** Registers with the Mellanox / NVIDIA OFED InfiniBand stack as a *peer memory client* via `ib_register_peer_memory_client()`. Its job is to let an InfiniBand HCA DMA *directly* into and out of GPU VRAM with no CPU bounce buffer. This is the kernel half of **GPUDirect RDMA**, used by HPC apps, NCCL (NVIDIA's collective comms library), and distributed AI training across nodes.

It is the smallest of the five modules and depends on both `nvidia.ko` (for GPU memory descriptors) and the in-tree Mellanox `ib_core` module (for the peer-memory ABI).

---

## How the satellite modules wire to `nvidia.ko`

```
                userspace
                /  |   |  \
   X/Wayland   CUDA  AI/HPC  display server
       │        │      │         │
       ▼        ▼      ▼         ▼
   /dev/dri  /dev/nvidiactl  IB HCA  /dev/nvidia-modeset
       │        │      │         │
       ▼        ▼      ▼         ▼
   ┌─────────┐  │  ┌────────────┐
   │  drm.ko │  │  │ peermem.ko │
   └────┬────┘  │  └─────┬──────┘
        │       │        │
        ▼       │        │
   ┌─────────┐  │        │
   │modeset  │  │        │
   │  .ko    │◄─┘        │
   └────┬────┘           │
        │   ┌────────────┘
        ▼   ▼
       ┌─────────┐         ┌──────────┐
       │nvidia.ko│◄────────│  uvm.ko  │
       └────┬────┘         └──────────┘
            │
            ▼
       PCIe + GSP firmware
```

Each arrow is either a chardev-on-chardev dependency or an `EXPORT_SYMBOL` link resolved at module load. `nvidia.ko` is always loaded first; the rest are pulled in by their symbol dependencies via `modprobe`.

---

## Footnotes

[^hmm]: Linux kernel documentation, **"Heterogeneous Memory Management (HMM)"** — the framework `nvidia-uvm.ko` uses to participate in CPU page tables and receive notifier callbacks. <https://docs.kernel.org/mm/hmm.html>
