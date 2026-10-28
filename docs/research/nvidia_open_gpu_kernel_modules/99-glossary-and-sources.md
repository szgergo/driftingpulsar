# 99 — Glossary and Sources

> **Reading order:** Reference material. Skim once after the index; revisit while reading the other files.

Pinned commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## Part A — Java-to-kernel glossary

| Java world | Kernel world |
|---|---|
| JVM | Linux kernel |
| `.jar` | `.ko` ("kernel object" — a loadable module) |
| `ClassLoader.loadClass()` | `insmod` / `modprobe` |
| `static { … }` initializer | `module_init()` macro |
| `ServletContext.destroy()` | `module_exit()` macro |
| RMI stub | `ioctl()` syscall on a character device |
| `DirectByteBuffer` mapped to a file | `mmap()` of a device's BAR memory |
| Spring `@Configuration` autowiring | `conftest.sh` choosing which `#ifdef` branches to compile |
| `ServiceLoader` callback | PCI `probe` callback |
| `ThreadPoolExecutor.submit()` (very loosely) | Writing a command to a GPU pushbuffer + ringing the doorbell |
| Calling a stored procedure on a different DB server | RPC from CPU-RM to GSP-RM across the shared queue |
| JDBC `Connection` ID | `NvHandle` |
| Spring Boot fat jar with bundled servlet container | `nvidia.ko` shipping with embedded GSP firmware running on a RISC-V core inside the GPU |

| Driver term you'll hit | Meaning, in Java-ish |
|---|---|
| `struct file_operations` | An interface — like `javax.servlet.Filter` — the kernel calls for `read`, `write`, `ioctl`, `mmap`, etc. |
| `ioctl(fd, cmd, arg)` | A typed RPC to a device; `cmd` is the method ID, `arg` is a pointer to the param struct. |
| `copy_from_user` / `copy_to_user` | Memcpy across the user/kernel address-space boundary — the kernel cannot just dereference a user pointer (it could be invalid, swapped out, or hostile). |
| `mmap` | Map a region of file/device into a process's address space, so accesses bypass syscalls (think `MappedByteBuffer`). |
| BAR (Base Address Register) | A PCI device's MMIO region — a window of physical addresses that, when read/written, talk to the device. |
| `request_irq` | Register an interrupt handler — a hardware-triggered callback. |
| Top half / bottom half | Top half = the immediate interrupt handler (must be fast, no sleeping). Bottom half = a scheduled work item that can sleep, allocate, lock. |
| `EXPORT_SYMBOL` | Make a function callable from other modules — like marking a method `public` instead of package-private. |
| `__init` / `__exit` | Annotations that put code into special sections that can be freed after init, or only kept if the module is removable. |
| Handle (`NvHandle`) | An opaque 32-bit token referring to an RM object — like a JDBC `Connection` ID. |
| Class (`hClass`) | The *type* of an RM object — `NV01_DEVICE_0`, `KEPLER_CHANNEL_GPFIFO_A`, `HOPPER_USERMODE_A`, … |
| Pushbuffer | A ring buffer of GPU commands the CPU writes into and the GPU reads — like a `BlockingQueue`, but the consumer is silicon. |
| Doorbell | A magic MMIO register that, when written, tells a co-processor (GSP or the GPU FIFO engine) "look at your queue head". |
| WPR (Write-Protected Region) | A range of VRAM that the GPU's MMU makes read-only to the host CPU, used to hold GSP firmware safely. |
| Channel | A GPU command-submission context — like a per-thread `ThreadPoolExecutor`. |
| RM / CPU-RM / GSP-RM | Resource Manager. Lives on the CPU (in the kernel module) **and** on the GSP RISC-V core (as firmware) since R515 (2022). |

---

## Part B — In-tree source files referenced

All at SHA `57130a2702d565be81200ea2e114abcb0455e8bb`.

- [`README.md`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/README.md) — supported GPUs (L182-183 Turing+ floor), OS-agnostic vs kernel-interface explanation, Nouveau section (L165-177), GSP firmware mandate (L9-12).
- [`kernel-open/nvidia/nv.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia/nv.c) — `module_init`, `nvidia_fops`, `nvidia_unlocked_ioctl`, `nvidia_ioctl`, `nv_register_chrdev`, `nv_start_device`, `nvidia_isr` (~163 KB file).
- [`kernel-open/nvidia/nv-pci.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia/nv-pci.c) — `nv_pci_driver`, `nv_pci_probe` (~line 786), `nv_pci_register_driver`.
- [`kernel-open/nvidia/nv-reg.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia/nv-reg.h) — `NVreg_*` module parameters.
- [`kernel-open/common/inc/nv-chardev-numbers.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/common/inc/nv-chardev-numbers.h) — major 195, minor layout for `/dev/nvidia*`.
- [`kernel-open/common/inc/nv-ioctl-numbers.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/common/inc/nv-ioctl-numbers.h) — Layer-1 ioctl numbers.
- [`kernel-open/conftest.sh`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/conftest.sh) — kernel-API probe machinery (~208 KB).
- [`kernel-open/Kbuild`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/Kbuild) — module include loop (L55-57), conftest invocation (L130-210).
- [`kernel-open/nvidia-uvm/uvm.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm.c) — UVM `module_init`, `uvm_fops`.
- [`kernel-open/nvidia-uvm/uvm_hmm.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_hmm.c) — HMM integration, `mmu_interval_notifier` use.
- [`kernel-open/nvidia-uvm/uvm_ioctl.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_ioctl.h) — UVM ioctl numbers and param structs.
- [`kernel-open/nvidia-uvm/uvm_gpu_isr.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_gpu_isr.c) — UVM top-half participation in `nvidia_isr`.
- [`kernel-open/nvidia-modeset/nvidia-modeset-linux.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-modeset/nvidia-modeset-linux.c) — `nvkms_init`, `EXPORT_SYMBOL(nvKmsKapiGetFunctionsTable)`.
- [`kernel-open/nvidia-drm/nvidia-drm-drv.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-drm/nvidia-drm-drv.c) — `struct drm_driver nv_drm_driver`.
- [`kernel-open/nvidia-peermem/nvidia-peermem.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-peermem/nvidia-peermem.c) — `ib_register_peer_memory_client`.
- [`src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c) — `_kgspRpcSendMessage`, `_kgspRpcRecvPoll`, `kgspInitRm_IMPL` (~231 KB).
- [`src/nvidia/src/kernel/gpu/gsp/message_queue_cpu.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/gsp/message_queue_cpu.c) — `GspMsgQueueSendCommand`, 256 KB queue sizing.
- [`src/nvidia/arch/nvalloc/unix/include/nv_escape.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/unix/include/nv_escape.h) — RM escape codes `0x27..0x5F`.
- [`src/nvidia/arch/nvalloc/unix/src/escape.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/unix/src/escape.c) — `RmIoctl`, `RmValidateIoctl`, `RmIoctlsTable`.
- [`src/nvidia/arch/nvalloc/common/inc/gsp/gsp_fw_wpr_meta.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/common/inc/gsp/gsp_fw_wpr_meta.h) — WPR2 layout.
- [`src/nvidia/arch/nvalloc/common/inc/nv-firmware.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/common/inc/nv-firmware.h) + [`nv-firmware-chip-family-select.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/common/inc/nv-firmware-chip-family-select.h) — `gsp_tu10x.bin` / `gsp_ga10x.bin` selection.
- [`src/nvidia/src/kernel/gpu/fifo/usermode_api.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/fifo/usermode_api.c) — `HOPPER_USERMODE_A`, BAR1 doorbell mapping for the zero-syscall launch path.

---

## Part C — External credible sources

**Tier 1 — Official NVIDIA documentation**

- NVIDIA Developer Blog, **"NVIDIA Releases Open-Source GPU Kernel Modules"** (May 11, 2022). Original announcement; explicitly states the open kernel-mode driver shares firmware and userspace stacks with the proprietary driver. <https://developer.nvidia.com/blog/nvidia-releases-open-source-gpu-kernel-modules/>
- NVIDIA Developer Blog, **"NVIDIA Transitions Fully Towards Open-Source GPU Kernel Modules"** (2024). Announces R560 making the open modules the default install for supported GPUs. <https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules/>
- **GSP firmware README (driver 510)**. Earliest official explanation of GSP and the firmware blob's role. <https://download.nvidia.com/XFree86/Linux-x86_64/510.39.01/README/gsp.html>
- **CUDA C Programming Guide.** Programming model, memory hierarchy, thread execution. <https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html>
- **CUDA Driver API reference.** What `libcuda.so` exposes. <https://docs.nvidia.com/cuda/cuda-driver-api/>
- **NVIDIA Developer Blog, "CUDA Refresher: The CUDA Programming Model"** (2020). Beginner-friendly intro to `blockIdx`, `threadIdx`, SM execution model. <https://developer.nvidia.com/blog/cuda-refresher-cuda-programming-model/>
- **NVIDIA Developer Blog, "NVIDIA Hopper Architecture In-Depth."** Tensor Memory Accelerator + asynchronous command submission context. <https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/>

**Tier 2 — Upstream Linux**

- Linux kernel documentation, **"Heterogeneous Memory Management (HMM)."** The framework `nvidia-uvm.ko` integrates with. <https://docs.kernel.org/mm/hmm.html>
- **`linux-firmware.git`**, `nvidia/` directory — where signed GSP blobs (`gsp_tu10x.bin`, `gsp_ga10x.bin`) ship to distros. <https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/nvidia>

**Tier 3 — Adjacent open-source projects**

- **Nouveau project page.** Upstream reverse-engineered NVIDIA driver; relationship and convergence on GSP firmware. <https://nouveau.freedesktop.org/>

**Tier 4 — Independent technical journalism (referenced but not directly quoted)**

- LWN, **"An end to the NVIDIA kernel-driver wars?"** (2022, paywalled — cite-only). <https://lwn.net/Articles/894940/>

**Sources that failed to fetch directly during research** (cited only as references):

- Phoronix coverage articles — 403/SPA renders without JS.
- LWN article 894940 — paywall.

---

## Part D — Recommended source-reading order

If you want to study the code yourself after reading this research:

1. `README.md` — high-level constraints (Turing+ floor, dual license, GSP mandate).
2. `kernel-open/Kbuild` — to understand the build entry points and conftest invocation.
3. `kernel-open/nvidia/nv.c` — start at `nvidia_init_module`, then `nvidia_fops`, then `nvidia_ioctl`. This is the spine of `nvidia.ko`.
4. `src/nvidia/arch/nvalloc/unix/src/escape.c` — the RM ioctl dispatcher; the bridge from Linux glue into portable RM.
5. `src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c` + `message_queue_cpu.c` — the RPC machinery to the GSP RISC-V core.
6. `kernel-open/nvidia-uvm/uvm.c` and `uvm_hmm.c` — the page-fault story for `cudaMallocManaged`.

---

## Part E — Confidence and limits

**Confident** (multiple primary sources; code visible in tree):

- The five-module layout, character device major 195 / minor map, OS-agnostic vs Linux-glue split.
- The GSP architecture (CPU-RM vs GSP-RM, doorbell + shared queue, 256 KB queue sizes, Turing+ requirement).
- The ioctl two-layer ABI: `NV_ESC_*` numbers above 200, RM escape codes `0x27..0x5F`, the dispatcher in `escape.c`, the `RmIoctlsTable` validator.
- The kernel-launch fast path through BAR1 doorbell mmaps (the `HOPPER_USERMODE_A`/`pBar1VF` code in `usermode_api.c` is in-tree at the pinned SHA).
- The conftest.sh approach to kernel-API portability and the two-phase build.

**Less certain** (shape is correct; exact numbers vary by driver branch / GPU generation):

- Firmware blob sizes (~36 MB / ~60 MB) — vary per branch.
- Whether the bottom half on a specific kernel uses `IRQ_WAKE_THREAD` vs a dedicated kthread workqueue — both paths exist depending on kernel version; the `nvidia_isr_common_bh` mention is accurate but the exact wiring is conftest-driven.
- The precise spelling of internal RPC message-type identifiers (e.g. `NV_VGPU_MSG_FUNCTION_GSP_RM_ALLOC`) — names follow this scheme but new ones are added every release.

**Deliberately not covered** (out of scope for "how it works"):

- Power management, ACPI quirks, RTD3.
- vGPU / SR-IOV / Confidential Compute.
- DisplayPort link training, HDR, multi-monitor sync.
- Specific control commands inside `NV_ESC_RM_CONTROL` (thousands; defined under `src/common/sdk/nvidia/inc/ctrl/`).
- Nouveau internals — only the *relationship* is described.
