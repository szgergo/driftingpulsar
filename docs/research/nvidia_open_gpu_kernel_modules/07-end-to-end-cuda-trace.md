# 07 — End-to-End Trace: `cudaMallocManaged` → Kernel Launch → Sync

> **Reading order:** This is the payoff file. It assumes `02`, `04`, and `06` for vocabulary; if anything looks unfamiliar, follow the cross-reference links.

All in-tree citations pinned to commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## The minimal program

```c
#include <cuda_runtime.h>

__global__ void vectorAdd(float *a, float *b, float *c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) c[i] = a[i] + b[i];
}

int main(void) {
    int N = 1 << 20;
    float *a, *b, *c;
    cudaMallocManaged(&a, N*sizeof(float));    // (1)
    cudaMallocManaged(&b, N*sizeof(float));
    cudaMallocManaged(&c, N*sizeof(float));
    vectorAdd<<<(N+255)/256, 256>>>(a, b, c, N); // (2)
    cudaDeviceSynchronize();                     // (3)
    cudaFree(a); cudaFree(b); cudaFree(c);
    return 0;
}
```

| Line | What conceptually happens |
|---|---|
| 1–3 | Allocate Unified Memory — a single virtual address valid on both CPU and GPU. Two ioctls per allocation: one to `nvidia.ko` (RM-side), one to `nvidia-uvm.ko` (UVM-side). |
| 2 | `nvcc` rewrites the `<<<…>>>` syntax into a call to `cudaLaunchKernel()` inside `libcuda.so`, which encodes the launch as **pushbuffer commands** + a single doorbell write. **No syscall.** |
| 3 | Issue an `NV_ESC_RM_CONTROL` ioctl to wait for the GPU channel to drain. The kernel polls GSP, which polls the SMs. |

**Java analogy.** `cudaMallocManaged` is like allocating a `ByteBuffer` that is simultaneously visible to your JVM heap *and* a remote NIC's DMA engine; the hardware decides which physical DRAM holds the bytes at any moment, migrating transparently on page faults. The kernel launch `<<<>>>` is like submitting a `Callable` to a `ThreadPoolExecutor` with 10 000 threads — but the job queue is a circular ring buffer mapped directly into your process memory, not a kernel syscall.

---

## What `libcuda.so` is

`libcuda.so` (the **CUDA Driver API** library) is NVIDIA's User-Mode Driver. It ships as a *closed-source* binary alongside the open kernel modules. From NVIDIA's 2022 announcement: *"the open-source kernel-mode driver works with the same firmware and the same user-mode stacks such as CUDA, OpenGL, and Vulkan."*[^nv2022]

When a CUDA app first touches any CUDA API, `libcuda.so` lazily initializes:

1. **Open the device files**: `/dev/nvidiactl`, `/dev/nvidia0`, `/dev/nvidia-uvm`.
2. **Version handshake**: `ioctl(nvidiactl, NV_ESC_CHECK_VERSION_STR=210, …)` to ensure UMD ↔ KMD version match.
3. **Allocate RM client / device / subdevice / channel** via `NV_ESC_RM_ALLOC` ioctls.
4. **`mmap` the pushbuffer and the BAR1 doorbell** into process memory.

After step 4, the process is ready to launch kernels with zero syscalls.

---

## Phase 1 — `cudaMallocManaged(&a, …)`

1. `libcuda.so` issues `ioctl(nvidiactl_fd, NV_ESC_RM_ALLOC=0x2B, NVOS21_PARAMETERS{…})` — a request to RM to allocate a memory object in the unified VA space.
2. Linux dispatches to `nvidia_unlocked_ioctl` → `nvidia_ioctl`. `copy_from_user` pulls the param struct into kernel memory. The default branch calls `rm_ioctl`.
3. `RmIoctl` in `escape.c` validates the size against `RmIoctlsTable`, dispatches on `hClass`, and ultimately calls `Nv04AllocWithSecInfo`.
4. CPU-RM packs an `NV_VGPU_MSG_FUNCTION_GSP_RM_ALLOC` RPC, calls `GspMsgQueueSendCommand` to put it in the 256 KB queue, then `kgspSetCmdQueueHead_HAL` writes the doorbell register.
5. The RISC-V core wakes, GSP-RM allocates the VA range and programs the GPU MMU, writes a status to the status queue, raises a SWGEN0 CPU interrupt.
6. `_kgspRpcRecvPoll` (which has been spinning) sees the reply, returns up the stack.
7. `nvidia_ioctl` `copy_to_user`'s the populated struct (now containing the allocated handle / address) back to userspace; returns 0.
8. `libcuda.so` then issues `ioctl(uvm_fd, UVM_REGISTER_GPU_VASPACE, …)` to register the allocation with UVM so page faults can be handled.
9. `cudaMallocManaged` returns `cudaSuccess`, with `a` pointing into the unified VA range.

---

## Phase 2 — `vectorAdd<<<…>>>` — the no-syscall fast path

1. `libcuda.so` encodes the launch (grid/block dims, args, kernel handle) into a sequence of GPU command words using NVIDIA's proprietary command-buffer encoding.
2. It writes those words to its pushbuffer ring buffer — in *process* memory, which was mapped during channel setup.
3. It issues a store fence, then writes one 32-bit word to the BAR1-mapped doorbell page. That is a direct PCIe MMIO write from userspace — **no kernel transition occurs**.
4. The GPU's FIFO engine reads the new pushbuffer entries, dispatches them to the compute engine; SMs run `vectorAdd` across 4096 thread-blocks of 256 threads each.
5. UVM may handle page faults along the way (first time the GPU touches `a`, `b`, `c`). That *does* enter the kernel via interrupts, but transparently to the application.

The BAR1 doorbell mapping is implemented for `HOPPER_USERMODE_A` (and earlier equivalents) in [`src/nvidia/src/kernel/gpu/fifo/usermode_api.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/fifo/usermode_api.c). The relevant comment + code:

```c
// HOPPER_USERMODE_A maps the FIFO doorbell register page into userspace via BAR1
if (bBar1Mapping) {
    pMemDesc = pKernelFifo->pBar1VF;    // Virtual Function doorbell in BAR1
    memClassId = NV01_MEMORY_SYSTEM;
}
```

---

## Phase 3 — `cudaDeviceSynchronize()`

1. `libcuda.so` issues `ioctl(nvidiactl_fd, NV_ESC_RM_CONTROL=0x2A, NVOS54_PARAMETERS{cmd=channel-wait-for-idle, …})`.
2. RM packs an RPC; GSP-RM waits for the SMs to drain, returns success.
3. The ioctl returns 0; `cudaDeviceSynchronize` returns `cudaSuccess`.

---

## Sequence diagram

```mermaid
sequenceDiagram
    participant App as User App
    participant LibCUDA as libcuda.so (UMD)
    participant NV as nvidia.ko<br/>nvidia_unlocked_ioctl
    participant RM as RM (escape.c)<br/>RmIoctl
    participant MQ as GSP Msg Queue
    participant GSP as GSP-RM<br/>(RISC-V firmware)
    participant HW as GPU HW<br/>(FIFO + SMs)

    Note over App,HW: === Phase 1: cudaMallocManaged ===
    App->>LibCUDA: cudaMallocManaged(&a, N)
    LibCUDA->>NV: ioctl(nvidiactl, NV_ESC_RM_ALLOC=0x2B, params)
    NV->>NV: copy_from_user, nv_validate_ioctls
    NV->>RM: rm_ioctl()
    RM->>RM: RmValidateIoctl(0x2B)<br/>Nv04AllocWithSecInfo()
    RM->>MQ: pack GSP_RM_ALLOC RPC
    MQ->>GSP: kgspSetCmdQueueHead_HAL (doorbell)
    GSP->>HW: program MMU / VA allocator
    HW-->>GSP: ack
    GSP->>MQ: status queue + SWGEN0 IRQ
    MQ-->>RM: _kgspRpcRecvPoll returns
    RM-->>NV: NV_OK
    NV->>LibCUDA: copy_to_user, ioctl returns 0
    LibCUDA->>NV: ioctl(uvm_fd, UVM_REGISTER_GPU_VASPACE, ...)
    NV-->>LibCUDA: 0
    LibCUDA-->>App: cudaSuccess

    Note over App,HW: === Phase 2: vectorAdd<<<>>> (zero syscalls) ===
    App->>LibCUDA: vectorAdd<<<N/256, 256>>>(...)
    LibCUDA-->>HW: write pushbuffer (mmap'd ring)
    LibCUDA-->>HW: write doorbell (BAR1 MMIO)
    HW->>HW: FIFO dispatches → SMs run kernel

    Note over App,HW: === Phase 3: cudaDeviceSynchronize ===
    App->>LibCUDA: cudaDeviceSynchronize()
    LibCUDA->>NV: ioctl(nvidiactl, NV_ESC_RM_CONTROL=0x2A, wait_idle)
    NV->>RM: rm_ioctl()
    RM->>MQ: RPC: wait-for-idle
    MQ->>GSP: doorbell
    GSP->>HW: wait SMs drain
    HW-->>GSP: idle
    GSP-->>MQ: status
    MQ-->>RM: poll returns
    RM-->>NV: NV_OK
    NV-->>LibCUDA: ioctl returns 0
    LibCUDA-->>App: cudaSuccess

    Note over App,HW: === Async: GPU interrupts ===
    HW->>NV: PCIe MSI-X interrupt
    NV->>NV: nvidia_isr() top half
    NV->>NV: IRQ_WAKE_THREAD → nvidia_isr_common_bh → rm_isr_bh
    Note over NV: handles UVM faults, GSP async msgs, ECC
```

---

## ASCII fallback (for renderers without Mermaid)

```
User App          libcuda.so         nvidia.ko            RM (escape.c)      GSP msg queue        GSP-RM (RISC-V)    GPU HW
   |                   |                   |                    |                   |                    |               |
   |--cudaMallocManaged->                  |                    |                   |                    |               |
   |                   |--ioctl(0x2B)----->|                    |                   |                    |               |
   |                   |          nvidia_unlocked_ioctl         |                   |                    |               |
   |                   |          copy_from_user                |                   |                    |               |
   |                   |          nv_validate_ioctls            |                   |                    |               |
   |                   |                   |--rm_ioctl()------->|                   |                    |               |
   |                   |                   |          RmIoctl() NV_ESC_RM_ALLOC     |                    |               |
   |                   |                   |          Nv04AllocWithSecInfo()        |                    |               |
   |                   |                   |                    |--GspMsgQueue----->|                    |               |
   |                   |                   |                    |   SendCommand()   |                    |               |
   |                   |                   |                    |--kgspSetCmdQueue->|--doorbell write--->|               |
   |                   |                   |                    |   Head_HAL()      |                    |--program HW-->|
   |                   |                   |                    |                   |                    |<--HW ACK------|
   |                   |                   |                    |                   |<--status queue-----|               |
   |                   |                   |                    |<--RecvPoll()==OK--|                    |               |
   |                   |                   |<--rm_ioctl(NV_OK)--|                   |                    |               |
   |                   |<--ioctl ret 0-----|copy_to_user        |                   |                    |               |
   |<--cudaSuccess-----|                   |                    |                   |                    |               |
   |                   |                   |                    |                   |                    |               |
   |--vectorAdd<<<>>>->|                   |                    |                   |                    |               |
   |          libcuda encodes pushbuffer   |                    |                   |                    |               |
   |                   |--write pushbuffer (mmap, NO syscall)------------------------------------------------>|          |
   |                   |--write doorbell  (BAR1 MMIO, NO syscall)---------------------------------------------->|          |
   |                   |                   |                    |                   |                    |<--FIFO exec-->|
   |                   |                   |                    |                   |                    |    SMs run    |
   |<--returns---------|                   |                    |                   |                    |               |
   |                   |                   |                    |                   |                    |               |
   |--cudaDeviceSync-->|--ioctl(0x2A)----->|--rm_ioctl()------->|--GSP RPC--------->|--wait for SMs----->|               |
   |                   |                   |                    |                   |<--idle-------------|               |
   |                   |                   |                    |<--RecvPoll()==OK--|                    |               |
   |<--cudaSuccess-----|<--ioctl ret 0-----|                    |                   |                    |               |
```

---

## One-paragraph summary

A CUDA application calls `cudaMallocManaged()`. `libcuda.so` (the closed-source UMD) issues two ioctls: first `NV_ESC_RM_ALLOC` (code `0x2B`) on `/dev/nvidiactl` to the open `nvidia.ko`, then `UVM_REGISTER_GPU_VASPACE` on `/dev/nvidia-uvm` to `nvidia-uvm.ko`. The `ioctl()` syscall transitions to ring 0; the kernel dispatches via `nvidia_unlocked_ioctl` → `nvidia_ioctl` → (after `copy_from_user` and validation) → `rm_ioctl` → `RmIoctl` in `escape.c`. The escape dispatch routes `NV_ESC_RM_ALLOC` to `Nv04AllocWithSecInfo()`, which packs an `NV_VGPU_MSG_FUNCTION_GSP_RM_ALLOC` RPC into a 256 KB shared-memory command queue, then writes the GSP doorbell register over PCIe. GSP-RM on the embedded RISC-V core wakes, programs the GPU MMU/VA allocator, writes a success status to the status queue, and raises a SWGEN0 CPU interrupt. Back on the CPU, `_kgspRpcRecvPoll` spins until it sees the matching sequence number, then unwinds back through `rm_ioctl` → `nvidia_ioctl` → `copy_to_user` → userspace. For the **kernel launch** (`<<<>>>`), no kernel crossing occurs: `libcuda.so` encodes commands into a pushbuffer ring that was `mmap`'d during context setup and triggers the GPU's FIFO engine with a single write to a BAR1-mapped doorbell — also `mmap`'d via the `HOPPER_USERMODE_A` class — crossing PCIe as a direct MMIO write that completely bypasses the kernel. Only `cudaDeviceSynchronize()` brings another ioctl (`NV_ESC_RM_CONTROL = 0x2A`) across the kernel/user boundary to wait for the channel to drain.

---

## Footnotes

[^nv2022]: NVIDIA Developer Blog, **"NVIDIA Releases Open-Source GPU Kernel Modules"**, May 11 2022. <https://developer.nvidia.com/blog/nvidia-releases-open-source-gpu-kernel-modules/>
