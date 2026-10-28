# 03 — `nvidia.ko` Load Lifecycle

> **Reading order:** After `02-repository-tour-and-modules.md`. This file walks the code path between `modprobe nvidia` and the first `cudaInit()` returning success. It cites `kernel-open/nvidia/nv.c` and `kernel-open/nvidia/nv-pci.c` heavily; you don't need to read those files first.

All in-tree references pinned to commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## What a Linux kernel module has to do

A kernel module (`.ko`) is a piece of code that the Linux kernel can dynamically load into its own address space and call directly. Once loaded, the module's functions run in **ring 0** (privileged CPU mode) with full access to physical memory, I/O ports, MMU control, interrupts, and PCI hardware.

To Linux, "talk to a piece of hardware" like a GPU requires:

- A **PCI driver** (`struct pci_driver`) whose `probe` callback is invoked whenever a PCI device matching its vendor/device-ID list appears (including hotplug).
- A **character device** (`struct file_operations`) so userspace processes can `open()` / `ioctl()` / `mmap()` it via files in `/dev`.
- An **interrupt handler** registered with `request_irq()`.
- **Memory mapping** functions so userspace can map GPU-visible buffers into its own address space.
- **Module init/exit** functions registered with `module_init()` and `module_exit()`.

`nvidia.ko` does all five.

---

## `module_init(nvidia_init_module)`

The entry point is registered with the standard Linux macro:

```c
// kernel-open/nvidia/nv.c
module_init(nvidia_init_module);
module_exit(nvidia_exit_module);
```

`nvidia_init_module()` does, in roughly this order:

1. **Read module parameters** (`NVreg_*` macros declared in [`kernel-open/nvidia/nv-reg.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia/nv-reg.h)). These are the `modprobe nvidia NVreg_EnableGpuFirmware=1 …` knobs.
2. **Allocate the global driver state** (locks, lists, per-CPU stacks used by RM).
3. **Register a Linux character device** with major **195**. `nv_register_chrdev()` calls `register_chrdev_region()` / `cdev_init()` / `cdev_add()`. Minor numbers are laid out in [`kernel-open/common/inc/nv-chardev-numbers.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/common/inc/nv-chardev-numbers.h): 0..247 for per-GPU `/dev/nvidia0..N`, 254 for `/dev/nvidia-modeset`, 255 for `/dev/nvidiactl`.
4. **Register the PCI driver**: `pci_register_driver(&nv_pci_driver)`. Linux will now call `nv_pci_probe()` for every NVIDIA PCI device currently present and any added later by hotplug. This is the moment the kernel actually finds out about each physical GPU.
5. **Set up sysfs entries** under `/sys/module/nvidia/parameters/` for module parameters; per-device entries get added during probe.
6. **Initialize the OS-agnostic RM** by calling into symbols exported by `nv-kernel.o_binary`.

---

## `nv_pci_probe()` — per-GPU lifecycle

For each NVIDIA PCI function discovered, Linux calls `nv_pci_probe()` (around line 786 of [`kernel-open/nvidia/nv-pci.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia/nv-pci.c)):

1. `pci_enable_device()` so Linux configures BARs and assigns interrupt vectors.
2. Read PCI configuration space; verify the GPU is a supported architecture (Turing+, otherwise refuse).
3. **Map BAR0** (the GPU's register window — typically 16 MB of MMIO space) into the kernel's virtual address space via `ioremap()`. This lets the kernel poke GPU registers as if they were memory.
4. Map BAR1 (the framebuffer aperture) and on Hopper+ the BAR3 doorbell aperture.
5. Allocate DMA-coherent system memory for the GSP command/status queues (see `04-gsp-firmware-rpc.md`).
6. Allocate the per-device structure (`nv_state_t`) and link it into the global list.
7. Call **`nv_start_device(nv)`**, which:
   - Loads and authenticates the GSP firmware blob (`/lib/firmware/nvidia/<version>/gsp_*.bin`),
   - Sets up the WPR2 (Write-Protected Region 2) in VRAM,
   - Boots the GSP RISC-V core (writes a register that lets it out of reset),
   - Performs the initial RPC handshake,
   - Registers the interrupt handler with `request_irq(..., nvidia_isr, IRQF_SHARED | IRQF_ONESHOT, ...)`.

Once `nv_start_device()` returns successfully, the device is *fully ready*: GSP-RM is alive on the RISC-V core, the command/status queues are wired up, and userspace can now `open("/dev/nvidia0")` and start issuing ioctls.

---

## `struct file_operations` — the kernel side of `/dev/nvidia*`

```c
// kernel-open/nvidia/nv.c
static struct file_operations nvidia_fops = {
    .owner          = THIS_MODULE,
    .poll           = nvidia_poll,
    .unlocked_ioctl = nvidia_unlocked_ioctl,
    .compat_ioctl   = nvidia_unlocked_ioctl,
    .mmap           = nvidia_mmap,
    .open           = nvidia_open,
    .release        = nvidia_close,
};
```

When `libcuda.so` does `open("/dev/nvidiactl")`, the kernel allocates a `struct file`, calls `nvidia_open()`, and from then on every `ioctl()` on that fd goes to `nvidia_unlocked_ioctl()`, every `mmap()` to `nvidia_mmap()`, and so on. See `06-ioctl-abi.md` for the dispatch.

---

## The interrupt path

When the GPU raises an interrupt (kernel completion, page fault, GSP message ready, error), a PCIe MSI-X interrupt fires on a CPU. Linux calls `nvidia_isr()` (the **top half**, runs with IRQs disabled):

```c
// kernel-open/nvidia/nv.c (abridged)
irqreturn_t nvidia_isr(int irq, void *arg)
{
    NvBool need_bh = NV_FALSE;
    NvBool rm_handled = rm_isr(nvl->sp[NV_DEV_STACK_ISR], nv, &need_bh);
    if (need_bh)
        return IRQ_WAKE_THREAD;          // schedule the bottom half kthread
    return rm_handled ? IRQ_HANDLED : IRQ_NONE;
}
```

The **bottom half** (`nvidia_isr_common_bh` → `rm_isr_bh`) runs in a kernel thread, can sleep, and drains async events (UVM faults, ECC errors, GSP-RM async messages, etc.). The UVM module *also* gets a peek at every interrupt via `nv_uvm_event_interrupt()` to claim UVM-related ones before RM — see the comment block at the top of [`kernel-open/nvidia-uvm/uvm_gpu_isr.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/kernel-open/nvidia-uvm/uvm_gpu_isr.c):

> "This is called from RM's top-half ISR (see: the `nvidia_isr()` function), and UVM is given a chance to handle the interrupt, before most of the RM."

This top-half / bottom-half split is the Linux convention: top half must be fast, bottom half can do the slow work.

---

## Module teardown

`rmmod nvidia` triggers `nvidia_exit_module()`, which symmetrically:

1. Calls `pci_unregister_driver()`, which calls `nv_pci_remove()` for every probed device.
2. `nv_pci_remove()` quiesces the device, shuts down GSP cleanly (`GSP_UNLOAD` RPC), frees the queues, releases IRQs, unmaps BARs.
3. Unregisters the chardev.
4. Releases the global state.

If any process still holds an open fd on `/dev/nvidia*`, Linux will refuse to unload — this is the standard "module is in use" error.

---

## Java analogy

If you squint, the lifecycle maps onto a JVM bringup:

| `nvidia.ko` step | Java analog |
|---|---|
| `module_init` | `Main.main` / `static {}` initializers |
| Module parameters (`NVreg_*`) | JVM `-D…` system properties |
| `pci_register_driver` | A `ServiceLoader` registration — Linux will call you back per discovered service |
| `nv_pci_probe` (per device) | Service callback running once per discovered hardware instance |
| Loading `gsp_*.bin`, booting GSP | Loading and starting a sidecar process the rest of your app talks to over RPC |
| `request_irq(nvidia_isr, …)` | Registering an event listener for an external signal |
| `nvidia_fops` chardev | An HTTP server handler table — file ops dispatch to ioctl/mmap/poll methods |
| `nvidia_exit_module` | JVM shutdown hooks running in reverse-registration order |

---

## Cross-references

- The chardev registered here is the entry point for everything in `06-ioctl-abi.md`.
- The GSP boot referenced in step 7 of probe is detailed in `04-gsp-firmware-rpc.md`.
- The shape of the interrupt handler maps to the UVM page-fault story in `05-satellite-modules.md`.
