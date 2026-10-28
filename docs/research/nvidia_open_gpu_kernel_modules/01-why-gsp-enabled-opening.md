# 01 — Why the GSP Firmware Split Enabled Opening the Driver

> **Reading order:** Read after `00-index.md`. This file gives the historical and architectural *why*. The mechanics it references (GSP boot, RPC queue, ioctl ABI) are detailed in files `03`–`06`.

---

## TL;DR

NVIDIA could not open the Linux kernel module before ~2022 because the kernel module contained the proprietary, hardware-specific logic for programming the GPU's silicon — open-sourcing it would have leaked deep IP. Starting with the **Turing** architecture (2018), NVIDIA GPUs include an embedded RISC-V/Falcon microcontroller called the **GPU System Processor (GSP)**. From driver branch **R515 onward (2022)**, the proprietary "Resource Manager" logic was extracted from the kernel module, recompiled for RISC-V, signed, and shipped as firmware that runs *on the GSP, inside the GPU*. The kernel module that remains is mostly Linux integration + an RPC client. *That* is what could be opened, and that is exactly what this repository is.[^nv2022][^gspreadme]

---

## What "Resource Manager" (RM) means

NVIDIA's drivers on every OS share a giant, portable subsystem called the **Resource Manager**, living in this repository under `src/nvidia/`. It is a hand-written C object system in which everything — physical GPUs, virtual address spaces, command channels, memory allocations, events, contexts — is modeled as an object with:

- A 32-bit `NvHandle` (essentially an opaque ID),
- A class tag (`hClass`) such as `NV01_ROOT_CLIENT`, `NV01_DEVICE_0`, `NV20_SUBDEVICE_0`, `KEPLER_CHANNEL_GPFIFO_A`, `HOPPER_USERMODE_A`, …
- A parent/child hierarchy,
- Explicit reference counting and lifetime rules.

A Java analogy: imagine a single global `Map<Long, Object>` keyed by handle, every object tagged with its class and pointing at its parent, and a capability check before any operation can touch it. RM is exactly that, written by hand in C with explicit allocation and free. The escape codes you'll meet in `06-ioctl-abi.md` (`NV_ESC_RM_ALLOC`, `NV_ESC_RM_CONTROL`, `NV_ESC_RM_FREE`) are how userspace asks RM to allocate, mutate, or free these objects.

Before Turing, RM lived **entirely on the host CPU**. Its source code contained the secret register layouts of every supported GPU. Opening it would have meant publishing those layouts.

---

## Enter GSP

The **GPU System Processor (GSP)** is a small **RISC-V** core (Falcon on the earliest Turing parts) on the GPU die, sitting alongside the SMs, copy engines, and display engines. It is not user-programmable — it runs only firmware that NVIDIA has signed.

From R515 onward, NVIDIA ships a copy of RM, recompiled for RISC-V, as part of that firmware blob — this is **GSP-RM**. The kernel-side RM (now called **CPU-RM**) was demoted to a thin client of GSP-RM. The split looks like this:

| What runs on the host CPU (in `nvidia.ko`) | What runs on the GSP RISC-V core (in `gsp_*.bin`) |
|---|---|
| `/dev/nvidia*` chardev, ioctl dispatch, `copy_from_user` | The bulk of Resource Manager — channel setup, MMU programming, allocator, fault servicing, performance counters |
| Linux PCI driver, interrupt registration, bottom-half scheduling | Direct GPU register pokes (BAR0 access from inside the GPU) |
| GSP boot, firmware authentication, WPR2 setup | The "secret" hardware-specific logic (formerly the reason the driver was closed) |
| RPC client: `_kgspRpcSendMessage`, `_kgspRpcRecvPoll` | RPC server: GSP-side LibOS + GSP-RM |
| Loads firmware blob from `linux-firmware.git` | (nothing CPU-specific — it is the GPU) |
| UVM page-fault top-half routing | Notifies CPU when the fault buffer fills |

Once the proprietary register-poking logic moved *into* the GPU as signed firmware, the *kernel-side* code became safe to release. The repository `README.md` states this directly:

> "These kernel modules require the use of the GSP firmware-based driver model where the GPU is initialized and managed by the GPU System Processor."[^readme]

And NVIDIA's 2022 announcement says:

> "The open-source kernel-mode driver works with the same firmware and the same user-mode stacks such as CUDA, OpenGL, and Vulkan."[^nv2022]

In other words: the *open* module + the *signed firmware* + the *closed userspace* (`libcuda.so` et al.) together make up the same complete driver stack the proprietary install gave you, just sliced differently.

---

## Hardware floor: Turing or newer

Because the entire design depends on GSP existing on the GPU, this repository **does not support pre-Turing GPUs**. Specifically: Maxwell, Pascal, and Volta have no GSP and cannot be driven by this code at all. The `README.md` enumerates the supported architectures at L182-183.[^readme]

This is also why Drifting Pulsar's GPU-mental-model fiction (see `../03-gpu-cuda-foundations.md`) can safely assume "the GPU has its own scheduler that you submit work to" without qualifying for ancient hardware — on modern NVIDIA silicon, this is *literally* what happens, with a RISC-V core inside the chip doing the scheduling.

---

## Timeline

| Year | Event |
|---|---|
| 2018 | Turing ships with the first GSP. |
| 2021 | NVIDIA starts moving RM logic into GSP firmware as an internal effort. |
| **May 2022** | **R515 released. NVIDIA publishes open-gpu-kernel-modules on GitHub** with dual MIT + GPLv2 license.[^nv2022] |
| 2023–2024 | Driver matures; major distros (Debian, Fedora, Ubuntu) begin packaging it as an option. |
| **2024** | **R560 makes the open modules the default install for supported GPUs.**[^nv2024] |
| 2024+ | Nouveau begins adopting NVIDIA's GSP firmware itself (kernel 6.7+), borrowing the same architectural advantage. |

---

## Why this matters for Drifting Pulsar

Three concrete design ideas the GSP split validates:

1. **A "scheduler" that lives outside the player's machine is not a fantasy** — real silicon does this; the simulated planet's scheduler can plausibly mirror an RPC-style command/status queue with doorbell semantics. See `04-gsp-firmware-rpc.md` for the queue mechanics.
2. **There is a real distinction between "kernel-fast work" and "hot-path work that bypasses the kernel entirely"** — the BAR1 doorbell + pushbuffer mmap is the canonical example. The game's local-vs-planetary dual layer (per `../../summary.md`) has a real-world analog. See `07-end-to-end-cuda-trace.md` for the trace.
3. **The "RM object graph with handles and classes" pattern** is an excellent model for the in-game observer-node API surface — strongly-typed handles, parent/child lifetimes, capability checks at the boundary. This is more grounded than reinventing a fresh object model, and citation-worthy when arguing for the `.dp` language's resource model (see `../06-language-design-ownership-region-types.md`).

---

## Footnotes

[^nv2022]: NVIDIA Developer Blog, **"NVIDIA Releases Open-Source GPU Kernel Modules"**, May 11 2022. Key quote: *"the open-source kernel-mode driver works with the same firmware and the same user-mode stacks such as CUDA, OpenGL, and Vulkan."* <https://developer.nvidia.com/blog/nvidia-releases-open-source-gpu-kernel-modules/>

[^nv2024]: NVIDIA Developer Blog, **"NVIDIA Transitions Fully Towards Open-Source GPU Kernel Modules"**, 2024. Announces R560 as the first release where the open modules become the default install for supported GPUs. <https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules/>

[^gspreadme]: NVIDIA, **GSP firmware README** (driver 510). Earliest official explanation of the GSP firmware-based driver model. <https://download.nvidia.com/XFree86/Linux-x86_64/510.39.01/README/gsp.html>

[^readme]: Repository **`README.md`** at pinned SHA `57130a2702d565be81200ea2e114abcb0455e8bb`. Supported architecture list and Turing+ requirement (L182-183), GSP mandate (L9-12), Nouveau relationship (L165-177). <https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/README.md>
