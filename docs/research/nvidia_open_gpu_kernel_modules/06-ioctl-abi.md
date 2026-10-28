# 06 — The Two-Layer ioctl ABI

> **Reading order:** After `03-nvidia-ko-lifecycle.md`. This is the API surface `libcuda.so` actually talks to. The end-to-end trace in `07-end-to-end-cuda-trace.md` *uses* this ABI; here we describe its shape.

All citations pinned to commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## What `ioctl` is

`ioctl(fd, cmd, arg)` is Linux's catch-all "send a structured command to a device" syscall:

- `fd` — an open file descriptor for a character device (like `/dev/nvidiactl`).
- `cmd` — a 32-bit integer built from `_IOR`/`_IOW`/`_IOWR` macros, encoding direction, magic byte, command number, and the size of `arg`.
- `arg` — a pointer to a user-space struct the kernel will copy in and possibly write back.

It is essentially a typed RPC. NVIDIA uses it as the *primary* interface between `libcuda.so` and the kernel module.

---

## Two layers of ioctl numbers

The driver has two stacked namespaces of command codes.

### Layer 1 — Linux-side ioctl numbers

In [`kernel-open/common/inc/nv-ioctl-numbers.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/common/inc/nv-ioctl-numbers.h):

```c
#define NV_IOCTL_MAGIC          'F'
#define NV_IOCTL_BASE           200
#define NV_ESC_CARD_INFO        (NV_IOCTL_BASE + 0)    // 200
#define NV_ESC_CHECK_VERSION_STR (NV_IOCTL_BASE + 10)  // 210
#define NV_ESC_IOCTL_XFER_CMD   (NV_IOCTL_BASE + 11)   // 211  ← trampoline for big args
…
```

These are the *real* `_IOWR('F', n, type)` numbers the kernel sees as the second argument to `ioctl()`. `NV_ESC_IOCTL_XFER_CMD` is a special trampoline that lets the driver carry arguments larger than the 14-bit `_IOC_SIZE` field by passing a `(pointer, size)` pair via `nv_ioctl_xfer_t`.

### Layer 2 — RM escape codes

In [`src/nvidia/arch/nvalloc/unix/include/nv_escape.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/unix/include/nv_escape.h):

```c
#define NV_ESC_RM_ALLOC_MEMORY  0x27
#define NV_ESC_RM_FREE          0x29
#define NV_ESC_RM_CONTROL       0x2A   // the mega-dispatcher
#define NV_ESC_RM_ALLOC         0x2B
#define NV_ESC_RM_MAP_MEMORY    0x4E
…                                       // codes 0x27..0x5F
```

These are *not* full Linux ioctl numbers; they're command codes *inside* the RM payload. Userspace packs them into the standard ioctl shape. The header comment is explicit:

> "NOTE: Any new ioctls added here should also be added to `RmValidateIoctl()` in `escape.c` or `rm_validate_ioctls()` in `osapi.c`."

---

## Dispatch flow

```
libcuda.so
   │  ioctl(fd, cmd, arg)
   ▼
Linux syscall layer
   │
   ▼
nvidia_unlocked_ioctl()          (kernel-open/nvidia/nv.c)
   │
   ▼
nvidia_ioctl()                   ← copy_from_user, nv_validate_ioctls, switch
   │
   ├── Linux-specific commands handled inline
   │     (NV_ESC_CHECK_VERSION_STR, NV_ESC_CARD_INFO, …)
   │
   └── default → rm_ioctl()      (glue into portable RM)
                     │
                     ▼
                  RmIoctl()      (src/nvidia/arch/nvalloc/unix/src/escape.c)
                     │
                     ├── RmValidateIoctl(cmd, size)   ← size check vs RmIoctlsTable
                     │
                     └── switch (cmd):
                            case NV_ESC_RM_ALLOC:    → Nv04AllocWithSecInfo()
                            case NV_ESC_RM_CONTROL:  → Nv04ControlWithSecInfo()
                            case NV_ESC_RM_FREE:     → Nv04FreeWithSecInfo()
                            …
                                       │
                                       ▼
                                if GPU resource needs hardware:
                                   pack RPC → push to command queue → ring doorbell
                                   → GSP-RM does the work → status queue → return
```

The `default` branch in `nvidia_ioctl` is the bridge from Linux-specific code to portable RM. `rm_ioctl` is a tiny shim in the glue layer; `RmIoctl` in [`escape.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/unix/src/escape.c) is the real dispatcher and lives in the portable core.

---

## Validation: `RmValidateIoctl` and `RmIoctlsTable`

`escape.c` defines a static table that pairs each RM escape code with the *expected* user-payload size. The validator refuses any ioctl whose size doesn't match:

```c
// src/nvidia/arch/nvalloc/unix/src/escape.c (abridged)
NV_STATUS RmValidateIoctl(NvU32 cmd, NvU32 size)
{
    static const struct { unsigned int cmdKey; unsigned int paramSize; } RmIoctlsTable[] = {
        _RM_ESC_IOCTL_ENTRY(NV_ESC_STATUS_CODE,         nv_ioctl_status_code_t),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_ALLOC_MEMORY,     nv_ioctl_nvos02_parameters_with_fd),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_ALLOC_OBJECT,     NVOS05_PARAMETERS),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_FREE,             NVOS00_PARAMETERS),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_CONTROL,          NVOS54_PARAMETERS),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_DUP_OBJECT,       NVOS55_PARAMETERS),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_SHARE,            NVOS57_PARAMETERS),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_MAP_MEMORY,       nv_ioctl_nvos33_parameters_with_fd),
        _RM_ESC_IOCTL_ENTRY(NV_ESC_RM_UNMAP_MEMORY,     NVOS34_PARAMETERS),
        // …
    };
    if (arg_cmd == NV_ESC_RM_ALLOC) {
        // NV_ESC_RM_ALLOC is special: accepts NVOS21 (legacy) or NVOS64 (access-aware)
        if (size == sizeof(NVOS64_PARAMETERS) || size == sizeof(NVOS21_PARAMETERS))
            return NV_OK;
    }
    // …
}
```

The dispatcher itself is a large `switch` on `cmd`. The `NV_ESC_RM_ALLOC` arm shows the legacy/modern split:

```c
case NV_ESC_RM_ALLOC:
{
    NVOS21_PARAMETERS *pApi = data;
    NVOS64_PARAMETERS *pApiAccess = data;
    NvBool bAccessApi = (dataSize == sizeof(NVOS64_PARAMETERS));

    switch (pApi->hClass) {
        case NV01_ROOT:
        case NV01_ROOT_CLIENT:     NV_CTL_DEVICE_ONLY(nv); break;
        default:                   NV_CTL_DEVICE_ONLY(nv); break;
    }
    if (!bAccessApi)
        Nv04AllocWithSecInfo(pApi, secInfo);
    else
        Nv04AllocWithAccessSecInfo(pApiAccess, secInfo);
    break;
}
```

`Nv04AllocWithSecInfo` is the RM's internal allocator. For GPU-backed resources (channels, memory), it eventually packs a `GSP_RM_ALLOC` RPC and ships it to the GSP via the path described in `04-gsp-firmware-rpc.md`.

---

## `NV_ESC_RM_CONTROL` — the mega-dispatcher

`NV_ESC_RM_CONTROL` (`0x2A`) is *not* one operation but a dispatcher for **thousands** of "control commands" identified by a 32-bit command code (e.g. `NV2080_CTRL_CMD_GPU_GET_INFO_V2`, `NV0080_CTRL_CMD_GR_INFO_GET`, …) defined in SDK headers under `src/common/sdk/nvidia/inc/ctrl/`. Userspace says "execute control command X on object handle H with this param struct". Most of `libcuda.so`'s steady-state communication with the kernel uses `NV_ESC_RM_CONTROL`.

It is the kernel-side equivalent of a giant `Map<MethodId, MethodHandler>` — same shape as an RPC service registry in any large RPC framework.

---

## Userspace command submission bypasses ioctl entirely

The most important *performance* property of the ABI is what is **not** in it: a "launch this kernel" ioctl. Kernel launches do not cross the kernel boundary at all in steady state. Once `libcuda.so` has set up a channel and `mmap()`'d the BAR1 doorbell page — via the `HOPPER_USERMODE_A` object class implemented in [`src/nvidia/src/kernel/gpu/fifo/usermode_api.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/fifo/usermode_api.c) — every launch is a pushbuffer write plus an MMIO doorbell write entirely in userspace:

```c
// src/nvidia/src/kernel/gpu/fifo/usermode_api.c (abridged)
if (bBar1Mapping)
{
    pMemDesc = bPrivMapping ? pKernelFifo->pBar1PrivVF
                            : pKernelFifo->pBar1VF;  // VF doorbell in BAR1
    memClassId = NV01_MEMORY_SYSTEM;
}
NV_CHECK_OK_OR_RETURN(LEVEL_ERROR,
    memConstructCommon(pMemory, memClassId, 0, pMemDesc, ...));
```

The application `mmap`s the memory descriptor backed by BAR1, getting a userspace pointer to the doorbell register. Writing to it requires no kernel transition — it is a direct PCIe MMIO write. See `07-end-to-end-cuda-trace.md` for how this fits into a full CUDA call.

---

## Cross-references

- The full request-response cycle, including the GSP RPC under `NV_ESC_RM_ALLOC`, is traced in `07-end-to-end-cuda-trace.md`.
- The RPC mechanics this dispatcher ultimately drives are in `04-gsp-firmware-rpc.md`.
- The chardev that hosts this ABI is the one set up in `03-nvidia-ko-lifecycle.md`.
