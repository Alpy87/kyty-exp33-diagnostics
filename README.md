# PPSA17599 gfx ring stall — diagnostics for KytyPS5-Native issue #61

Hang dump and diagnostics for **[MastaG/KytyPS5-Native#61](https://github.com/MastaG/KytyPS5-Native/issues/61)**
— *"[GAME] PPSA17599 (Clair Obscur: Expedition 33 01.500.300): native GPU gfx ring stalls
in a wave after leaving the title; CP/SPI 100%, CB/DB idle"*.

## Setup

| | |
|---|---|
| Host | `main-pc` (liad-main), BC-250 |
| CUs | 38 (`amdgpu.bc250_cc_wgp_mask=0x0f,0x1f,0x1f,0x1f`) |
| Kernel | `7.3.8-2.496-cachyos-bc250` |
| amdgpu | `gpu_recovery=0 lockup_timeout=10000 sched_policy=2 vm_update_mode=0 cwsr_enable=0` |
| Kyty build | `bc250-nightly-20261217-0957-372df08` (372df08) |
| Title | `PPSA17599`, `.zar` from the 40.9 GB debug PKG (01.500.300) |

Flags (title-defaults), nothing else changed:

```
KYTY_DIRECT_MEMORY_SHRINK_MB=3072
KYTY_NATIVE_GPU_GS_CUS_PER_SH=6
KYTY_NATIVE_GPU_HANG_DUMP=<dir>
KYTY_NATIVE_GPU_BREADCRUMBS=<dir>/crumbs
```

The shrink and the GS CU limit are not what causes the hang — with them the title
reaches the loading screen and stalls the same way, and the memory pressure is gone
(2.5–3.2 GB free, swap untouched).

## What the dump shows

All 186 wait lines are on **slot 1, seq 478/479**, and `unmet_labels.txt` lists four
labels that are never signalled:

```
slot 1 (KFD) seq 478 dw 7267 wait 0x1e407b9978 ref 0x1 mask 0xffffffff CPU reads 0x0  <-- UNMET
slot 1 (KFD) seq 478 dw 7464 wait 0x1e407b6d88 ref 0x1 mask 0xffffffff CPU reads 0x0  <-- UNMET
slot 1 (KFD) seq 478 dw 7471 wait 0x1e407b6e48 ref 0x1 mask 0xffffffff CPU reads 0x0  <-- UNMET
slot 1 (KFD) seq 478 dw 7478 wait 0x1e407b6f08 ref 0x1 mask 0xffffffff CPU reads 0x0  <-- UNMET
```

Four consecutive memory waits at the end of the same submission, `CPU reads 0x0` —
the wait is never satisfied because nothing writes the address. All four point into the
same 128 KB view `[0x1e407b0000, 0x1e407c0000)`.

`irq.txt`:

```
EOP log, gfx ring, guest queue 0: 1372 delivered, last ctx 0x0 1538.7 ms before this dump
tracker, guest queue 0: 451 delivered, last ctx 0x80000c3 2908.3 ms before this dump
```

The gfx ring stopped producing EOPs and the tracker stopped too — the wave never
reaches a state where it can write those four addresses, rather than a fence that is
merely late. Of the 186 wait lines, 91 have `CPU reads 0x1` (satisfied) and 95 have
`CPU reads 0x0` (still outstanding).

Native-watch trace from the log:

```
native watch: gfx stall: oldest gfx job 1521 ms old, no progress for 1503 ms, tracker 68640/0, stream 0/0, fault 0x0 status 0x00000000 (VMID 0, CID 0x0, read), context 0x0
native shadow: stop (watch: gfx stall): ... 9 unfinished segments with GPU waits, 269 guest waits released, rings STILL BUSY after 7477 ms
native watch: could not stop the title's GPU work before amdgpu's reset (10000 ms); shadow wrap on, last progress 9007 ms ago, CP_ME_HEADER_DUMP 0xc0004600
```

## Note on the BC-250 recovery

With `gpu_recovery=0` the board cannot recover from the ring timeout. Killing the
emulator does not help either: the thread ends up in `amdgpu_vm_fini` →
`dma_fence_default_wait` in state D, 16 kworkers pile up on the same fence, and the
ring keeps re-timing-out at 100 % GPU load until the host needs a hard reboot.

## Files

`exp33-diag.zip` contains:

- `exp33-hang/` — all 40 `slot*_seq*.bin` ring submissions (the stuck ones have no `_done`),
  `kfd_waits.txt`, `cpshadow.txt`, `cpshadow.bin`, `irq.txt`, `unmet_labels.txt`
- `exp33-crumbs/` — the 18 breadcrumb files
- `exp33-diag2.log` — the full Kyty log of that run
- `exp33-hw-stall.txt` — the stall trace with the host details
- `journalctl-k-stall-boot.txt` — kernel log of the boot with the stall

The slot files should be readable with `ib_dump.py`: `slot1_seq478` and `slot1_seq479`
are the compute slot submissions carrying the four unmet waits and are the only slot1
files without `_done`. On the gfx side `slot0_seq2911` and `slot0_seq2912` are the two
that never signalled; `slot0_seq2907` is the largest gfx submission and did signal.
