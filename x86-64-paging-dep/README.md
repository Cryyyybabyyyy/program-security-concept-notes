# x86-64 Paging, NX/DEP, and Page-Fault Handling

How a 64-bit virtual address becomes a physical byte, how NX/DEP
blocks instruction execution from data pages, and how the CPU and
Linux kernel handle the resulting page fault.

## Start here

The complete end-to-end chain is in note **06** — the 9-stage diagram
from OS initialisation through `SIGSEGV/SEGV_ACCERR`.

## Notes in order

| # | Note |
|---|---|
| 01 | [Concepts of process virtual memory space](01-concepts-virtual-memory-space.md) |
| 02 | [Virtual memory vs physical memory](02-virtual-vs-physical-memory.md) |
| 03 | [CR3 and page table walk](03-cr3-and-page-table-walk.md) |
| 04 | [Anatomy of a process's virtual address space](04-anatomy-of-virtual-address-space.md) |
| 05 | [How DEP works inside the CPU](05-how-dep-works-inside-the-cpu.md) |
| 06 | [Complete translation, DEP enforcement and exception chain](06-complete-translation-dep-exception-chain.md) |
| 07 | [Master revision cheat sheet](07-master-revision-cheat-sheet.md) |
