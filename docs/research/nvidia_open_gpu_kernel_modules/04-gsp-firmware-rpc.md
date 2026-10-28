# 04 — GSP Firmware and the CPU↔GSP RPC Channel

> **Reading order:** After `01-why-gsp-enabled-opening.md` (for context) and `03-nvidia-ko-lifecycle.md` (for where in boot this happens). This file is the deep dive on the actual mechanics.

Citations pinned to commit `57130a2702d565be81200ea2e114abcb0455e8bb`. Base URL:  
`https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/`

---

## What GSP is, physically

GSP (GPU System Processor) is a small **RISC-V** core (Falcon on the earliest Turing parts) sitting on the GPU die alongside the SMs, copy engines, and display engines. It is not user-programmable; it runs only firmware signed by NVIDIA. The firmware is split into a tiny secure bootloader plus a much larger payload, the latter containing **GSP-RM**: the bulk of the Resource Manager logic recompiled for RISC-V.[^gspreadme]

The firmware blobs ship in the upstream **`linux-firmware.git`** repository under `nvidia/`[^lfw], e.g.:

```
/lib/firmware/nvidia/610.43.02/gsp_tu10x.bin     # Turing
/lib/firmware/nvidia/610.43.02/gsp_ga10x.bin     # Ampere + Ada + Hopper + Blackwell
```

Approximate sizes: `gsp_tu10x.bin` is around 36 MB; `gsp_ga10x.bin` is around 60 MB. Exact sizes vary per branch.

Chip-family-to-firmware selection happens in [`src/nvidia/arch/nvalloc/common/inc/nv-firmware-chip-family-select.h`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/arch/nvalloc/common/inc/nv-firmware-chip-family-select.h).

---

## The CPU-RM / GSP-RM split

See the table in `01-why-gsp-enabled-opening.md`. The short version: CPU-RM (in `nvidia.ko`) is now a thin RPC client; GSP-RM (on the RISC-V core) does the substantive work of programming GPU hardware. They communicate exclusively over a pair of shared-memory ring buffers plus a doorbell register, established at GSP boot.

---

## The shared-memory queue

`GspMsgQueuesInit()` in [`src/nvidia/src/kernel/gpu/gsp/message_queue_cpu.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/gsp/message_queue_cpu.c) allocates a contiguous chunk of DMA-coherent system memory laid out as:

```
[ page table ][ RM command queue (256 KB) ][ RM status queue (256 KB) ]
```

Both queue sizes are constants in that file:

```c
// src/nvidia/src/kernel/gpu/gsp/message_queue_cpu.c
const NvLength defaultCommandQueueSize = 0x40000;   // 256 KB
const NvLength defaultStatusQueueSize  = 0x40000;   // 256 KB
```

At GSP boot, the CPU passes the page-table physical address to GSP via a hardware mailbox; GSP installs its own MMU mapping over those pages and now sees the same memory the CPU sees. Both sides use a standard single-producer / single-consumer ring buffer (`msgq`) with MCTP-framed messages, sequence numbers, and per-element checksums.

---

## Sending an RPC: `_kgspRpcSendMessage`

The implementation in [`src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/blob/57130a2702d565be81200ea2e114abcb0455e8bb/src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c) (abridged):

```c
static NV_STATUS _kgspRpcSendMessage(OBJGPU *pGpu, OBJRPC *pRpc, NvU32 *pSequence)
{
    vgpuHeader->sequence = *pSequence = pRpc->sequence++;

    NV_CHECK_OK_OR_RETURN(LEVEL_SILENT,
                          _kgspRpcSanityCheck(pGpu, pKernelGsp, pRpc));

    NV_STATUS s = GspMsgQueueSendCommand(pRpc->pMessageQueueInfo, pGpu); // ring write
    if (s != NV_OK) return s;

    kgspSetCmdQueueHead_HAL(pGpu, pKernelGsp,                           // doorbell
                            pRpc->pMessageQueueInfo->queueIdx, 0);

    _kgspAddRpcHistoryEntry(pRpc, pRpc->rpcHistory, &pRpc->rpcHistoryCurrent);
    return NV_OK;
}
```

Two steps: copy into the ring, then write a **doorbell** register. The doorbell is what wakes the RISC-V core. There is a store fence inside `GspMsgQueueSendCommand` before the queue head is updated — see the comment in `message_queue_cpu.c`:

> "If write after write (WAW) memory ordering is relaxed in a CPU, then it's possible that below msgq update reaches memory first followed by above portMemCopy data… Hence, a store fence is needed here."

That fence is critical: it ensures GSP sees the new command bytes *before* it sees the updated queue head.

---

## `GspMsgQueueSendCommand` — the ring-buffer producer

```c
// src/nvidia/src/kernel/gpu/gsp/message_queue_cpu.c (abridged)
NV_STATUS GspMsgQueueSendCommand(MESSAGE_QUEUE_INFO *pMQI, OBJGPU *pGpu)
{
    pCQE->mctpHeader = mctpCreateTransportHeader(1/*SOM*/, 1/*EOM*/, 0, 0, 0);
    pCQE->nvdmHeader = mctpCreateNvdmHeader(NVDM_TYPE_RM_RPC);
    pCQE->seqNum     = pMQI->txSeqNum;
    pCQE->checkSum   = _checkSum32(pSrc, msgLen);

    for (i = 0; i < nElements; i++) {
        pNextElement = (NvU8 *)msgqTxGetWriteBuffer(pMQI->hQueue, i);
        portMemCopy(pNextElement, pMQI->queueElementSizeMin,
                    pSrc, pMQI->queueElementSizeMin);
        pSrc += pMQI->queueElementSizeMin;
    }
    portAtomicMemoryFenceStore();                  // store fence!
    nRet = msgqTxSubmitBuffers(pMQI->hQueue, nElements);
    pMQI->txSeqNum++;
    return NV_OK;
}
```

This is a textbook lock-free producer: write payload, fence, advance head. The MCTP header (Management Component Transport Protocol — a DMTF standard) plus NVIDIA's NVDM payload tag plus a CRC32 checksum give GSP all the framing it needs.

---

## Receiving the reply: `_kgspRpcRecvPoll`

CPU-RM does **not** sleep on an interrupt for normal RPC replies; it spins in `_kgspRpcRecvPoll`, calling `_kgspRpcDrainEvents` (which reads from the status queue) until either the expected `(function, sequence)` reply arrives or a timeout fires:

```c
// src/nvidia/src/kernel/gpu/gsp/kernel_gsp.c (abridged)
static NV_STATUS _kgspRpcRecvPoll(OBJGPU *pGpu, OBJRPC *pRpc,
                                  NvU32 expectedFunc, NvU32 expectedSequence)
{
    gpuSetTimeout(pGpu, timeoutUs, &timeout,
                  GPU_TIMEOUT_FLAGS_BYPASS_THREAD_STATE);  // ~4.5–9 s default

    for (;;) {
        timeoutStatus = gpuCheckTimeout(pGpu, &timeout);

        rpcStatus = _kgspRpcDrainEvents(pGpu, pKernelGsp,
                                        expectedFunc, expectedSequence,
                                        rpcHandlerContext);

        switch (rpcStatus) {
        case NV_WARN_MORE_PROCESSING_REQUIRED:
            // Our response arrived!
            _kgspCompleteRpcHistoryEntry(pRpc->rpcHistory, pRpc->rpcHistoryCurrent);
            rpcStatus = NV_OK;
            goto done;
        case NV_OK:
            break;             // async events were processed; keep polling
        default:
            goto done;
        }
        if (timeoutStatus == NV_ERR_TIMEOUT) goto done;  // logs Xid 119
        osSpinLoop();
    }
done:
    pKernelGsp->bPollingForRpcResponse = NV_FALSE;
    return rpcStatus;
}
```

The `NV_WARN_MORE_PROCESSING_REQUIRED` return code is reused here as a private "your reply has arrived" signal so the polling loop can distinguish "I drained an unrelated async event" from "I drained the response you were waiting for".

**Why polling and not sleeping?** Latency. A typical GSP RPC completes in single-digit microseconds; the cost of going to sleep and being woken by an IPI would dominate. Async events (UVM faults, ECC errors) *do* use an interrupt + bottom-half path; only the synchronous request/response path polls.

The function also guards against recursive polling — quoted from a comment in the same file:

> "We do not allow recursive polling. This can happen if e.g. CPU-RM issues RPC-A to GSP and polls waiting for it to finish. While servicing RPC-A, GSP emits an async event back to CPU-RM."

Timeouts produce the famous **Xid 119** in `dmesg`.

---

## What GSP-RM actually does when it wakes

Once `kgspSetCmdQueueHead_HAL` writes the doorbell register, the RISC-V core running LibOS + GSP-RM wakes up. GSP-RM:

1. Reads the new command from the shared command queue.
2. Validates the RPC message type and parameters.
3. Programs the GPU's hardware registers directly (it has privileged BAR0 access from inside the GPU).
4. For an allocation, creates the hardware resources (channel, memory mapping, VA space, …) and returns a result.
5. Writes the result status and any output parameters into the **status queue**.
6. Raises a CPU interrupt via the GSP-to-CPU message path (typically a SWGEN0 interrupt).

The CPU-side polling loop sees the status-queue update before the IRQ is even necessary — the IRQ is more useful for async events than for replies.

---

## Why this matters for Drifting Pulsar

This whole subsystem is the textbook example of a **deterministic, RPC-driven offload** to a co-processor with its own memory protection domain. Three concrete lessons:

1. **The "submit a command, wait or poll for completion" pattern is real silicon, not a simulator-ism.** When the game shows `[scheduler] task accepted` followed later by `[scheduler] task complete`, that mirrors precisely what `_kgspRpcSendMessage` + `_kgspRpcRecvPoll` do in hardware.
2. **Fixed-size shared buffers with backpressure are how real systems handle bounded throughput.** The 256 KB command queue is finite; producers can stall waiting for space. Drifting Pulsar's planetary scheduler should likewise have visible, queryable queue depths, not infinite buffering.
3. **Polling vs. interrupting is a latency/throughput trade-off, not a moral one.** The game's "observer node" should be allowed to either spin-poll a region for low-latency response or sleep-wait for batched async events, with the choice being a meaningful tactical decision rather than a tutorial bullet point.

---

## Footnotes

[^gspreadme]: NVIDIA, **GSP firmware README** (driver 510). Earliest official explanation of the GSP firmware-based driver model. <https://download.nvidia.com/XFree86/Linux-x86_64/510.39.01/README/gsp.html>

[^lfw]: **`linux-firmware`** repository, `nvidia/` directory — where the signed GSP blobs (`gsp_tu10x.bin`, `gsp_ga10x.bin`) ship to distros. <https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/nvidia>
