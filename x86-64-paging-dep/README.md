# x86-64 Paging, NX/DEP, and Page-Fault Handling

How a 64-bit virtual address is translated into a physical address, how NX/DEP prevents instruction execution from non-executable memory pages, and how the CPU and Linux kernel handle the resulting page fault.
## Motivation
While learning binary exploitation, I became curious about the underlying mechanisms of Data Execution Prevention (DEP). These notes originated from three fundamental questions:
1. What is DEP?
2. How do the CPU and operating system kernel enforce DEP?
3. What happens when DEP is violated, how does the CPU report the violation, and how does the kernel handle it?
To answer these questions, I had to take a step back and study several underlying concepts in computer architecture and operating system internals.
### Topics Explored
- Process virtual address space and memory regions
- Virtual memory, physical memory and their relationship
- Virtual address structure and canonical addressing
- Paging and virtual-to-physical memory mappings
- How the kernel establishes mappings and assigns page permissions
- Virtual Page Number (VPN) decomposition and four-level paging
- Page table entries, control flags and the NX bit
- CR3 and hardware page table traversal
- Memory Management Unit (MMU) and address translation
- Translation Lookaside Buffer (TLB) and permission caching
- IA32_EFER.NXE and how the CPU interprets bit 63 as an execution restriction
- Hardware enforcement of memory permissions
- DEP violations and CPU-generated page fault exceptions
- CR2, page-fault error codes and the Interrupt Descriptor Table (IDT)
- Linux kernel exception handling and signal delivery
### Learning Objective
My objective was to understand DEP from first principles, tracing the entire mechanism from virtual memory management and hardware-assisted address translation to execution permission enforcement, exception generation and kernel-level fault handling.

These notes document that learning journey, including the questions I encountered, the underlying concepts I needed to understand and how those concepts ultimately connect to explain DEP.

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
