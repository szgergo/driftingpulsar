# NVIDIA Open GPU Kernel Modules — Research Index

> A beginner-friendly, citation-heavy deep dive into the NVIDIA open-source GPU kernel modules: how they load, what they do, why they were structured this way, and what *Drifting Pulsar* can learn from their architecture.

**Repository under study:** <https://github.com/NVIDIA/open-gpu-kernel-modules>  
**Pinned commit:** `57130a2702d565be81200ea2e114abcb0455e8bb` (driver `610.43.02`)  
**Base URL for all in-tree citations:**  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## Why this research is in the Drifting Pulsar repo

Drifting Pulsar's premise is that the player's machine is an "observer node" anchoring part of a simulated, GPU-like computational planet. The fiction works best when the simulated *world laws* actually mirror how real GPU stacks behave: command submission via doorbells and ring buffers, coherence boundaries enforced by an MMU, RPC-style offload to an embedded controller, and a hard split between a "hot loop" that bypasses the kernel and a "cold path" that does not.

The NVIDIA open kernel modules are one of the few **production, fully-open, end-to-end** examples of all of these mechanisms in a single codebase, with credible primary documentation. They map cleanly onto Drifting Pulsar's cross-cutting research themes (see `../00-index.md`):

- **GPU Mental Model** — the kernel modules expose, in concrete code, the pushbuffer / doorbell / FIFO / channel / SM execution model. The zero-syscall steady-state launch path (`HOPPER_USERMODE_A` + BAR1 doorbell mmap) is the canonical example of "userspace submits work, hardware executes asynchronously" that the game wants to dramatize.
- **Coherence / Ownership** — UVM's HMM integration shows what real hardware-enforced coherence ownership looks like in practice (page-fault-driven migration, `mmu_interval_notifier`), grounding the language-design research in file `../06-language-design-ownership-region-types.md`.
- **Lazy Graph Execution (adjacent)** — the CPU-RM → GSP-RM RPC queue is a real-world instance of "stage commands locally, flush in batches, wait for completion" that informs the lazy-execution research in `../07-lazy-graph-execution-frameworks.md`.

This research **does not** introduce new mechanics into the product brief; it serves as primary-source backing for claims about how GPU stacks actually work, so future mechanic proposals in `../../summary.md` can cite verifiable code rather than folklore.

---

## Reading order

The files are numbered for sequential reading but each one is independently citable.

1. **`01-why-gsp-enabled-opening.md`** — Historical context: what NVIDIA's Resource Manager (RM) is, what the GPU System Processor (GSP) is, and why moving most of RM onto a RISC-V core *inside the GPU* is what made open-sourcing the kernel side possible. **Start here** if you only read one file.
2. **`02-repository-tour-and-modules.md`** — Top-level layout, the `kernel-open/` vs `src/` split, the five (almost six) modules that get built, and the OS-agnostic-core / Linux-glue pattern.
3. **`03-nvidia-ko-lifecycle.md`** — What happens between `modprobe nvidia` and the first `cudaInit()` succeeding: `module_init` → PCI probe → GSP boot → chardev registration → IRQ wiring → teardown.
4. **`04-gsp-firmware-rpc.md`** — The shared 256 KB command/status queues, MCTP framing, store fences, `_kgspRpcSendMessage`, `_kgspRpcRecvPoll`, and the doorbell mechanism.
5. **`05-satellite-modules.md`** — `nvidia-uvm.ko` (UVM + HMM page faults), `nvidia-modeset.ko` (NVKMS), `nvidia-drm.ko` (DRM/KMS bridge), `nvidia-peermem.ko` (GPUDirect RDMA).
6. **`06-ioctl-abi.md`** — The two-layer ioctl ABI: Linux-side numbers (`NV_ESC_*` 200+) and RM escape codes (`NV_ESC_RM_ALLOC = 0x2B`, `NV_ESC_RM_CONTROL = 0x2A`, etc.), plus the `RmIoctl` dispatcher.
7. **`07-end-to-end-cuda-trace.md`** — A traceable walkthrough of `cudaMallocManaged` + `vectorAdd<<<>>>` + `cudaDeviceSynchronize`, including a Mermaid sequence diagram and an ASCII fallback. **The big-picture payoff file.**
8. **`08-build-system-and-conftest.md`** — Two-phase build (portable core → kbuild), and how `conftest.sh` solves Linux's unstable in-kernel API.
9. **`99-glossary-and-sources.md`** — A Java-architect-to-kernel-driver glossary, full source-file citation list pinned to the commit SHA, recommended source-reading order, and the external credible sources with URLs.

---

## Source tiering for this research

Following the conventions in `../00-index.md`:

- **Tier 1 — Official documentation from NVIDIA**
  - The `README.md` and inline source-code comments in the open-gpu-kernel-modules repo itself.
  - NVIDIA Developer Blog announcements for R515 (2022) and R560 (2024).
  - NVIDIA's published GSP firmware README (driver 510).
  - NVIDIA CUDA C Programming Guide and CUDA Driver API reference.
- **Tier 2 — Official documentation from upstream Linux**
  - kernel.org HMM (Heterogeneous Memory Management) docs — the framework `nvidia-uvm.ko` integrates with.
  - `linux-firmware.git` `nvidia/` tree — where the signed GSP firmware blobs ship to distros.
- **Tier 3 — Adjacent open-source projects with credible engineering write-ups**
  - The Nouveau project page — for the relationship between Nouveau's own GSP-firmware-based path and NVIDIA's open modules.
- **Tier 4 — Independent technical journalism (referenced but not directly quoted)**
  - LWN articles on the NVIDIA driver opening (paywalled, cite-only).

No Tier 5 (research papers) sources were needed; every claim in this research is backed by Tier 1–3 material, and every code-level claim cites a specific file at the pinned commit SHA.

---

## What this research deliberately does *not* cover

- Power management, ACPI quirks, RTD3 suspend/resume.
- vGPU / SR-IOV / Confidential Compute (the `nvidia-vgpu-vfio` module's directory is absent from the open tree).
- DisplayPort link training, HDR, multi-monitor frame sync.
- Specific control commands inside `NV_ESC_RM_CONTROL` (there are thousands, defined under `src/common/sdk/nvidia/inc/ctrl/`).
- Nouveau internals — only the *relationship* with this repo is described.

If a future Drifting Pulsar mechanic needs material from one of these areas, add a sibling file in this directory rather than expanding the existing ones.
