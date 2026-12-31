# x86-64 Virtual Memory, Paging and DEP - Master Revision Cheat Sheet

> [!info] Scope  
> x86-64 Linux, 48-bit canonical virtual addressing, four-level paging, standard 4 KiB pages and NX enabled.

# 1. Fundamental concepts

|Term|What to remember|
|---|---|
|Process|Running instance of a program|
|Virtual address space|Logical memory address space associated with a process|
|Virtual address (VA)|Identifies one logical byte|
|Physical address (PA)|Identifies one physical byte location|
|Virtual page|Group of 4,096 consecutive virtual byte addresses|
|Physical frame|4,096-byte block of physical memory|
|Page mapping|Association between a virtual page and a physical frame|
|VPN|Virtual Page Number identifying a virtual page|
|PFN|Physical Frame Number identifying a physical frame|
|Page offset|Position of a byte within a page|
|Paging|Mechanism for mapping virtual pages to physical frames|
|MMU|Memory Management Unit responsible for translation and permission enforcement|
|Page table walk|Hardware traversal of paging structures to obtain a translation|
|TLB|Cache of address translations and permissions|
|DEP|Data Execution Prevention|
|NX|No Execute|
|NXE|No-Execute Enable|

# 2. Important numbers

|Property|Value|
|---|--:|
|1 byte|8 bits|
|1 hexadecimal digit|4 bits|
|1 hexadecimal digit maximum|`0xF` = 15|
|64-bit address representation|8 bytes|
|64-bit hexadecimal representation|16 hex digits|
|Significant virtual address bits|48 bits|
|Sign extension|16 bits|
|VPN|36 bits|
|Page offset|12 bits|
|Individual paging index|9 bits|
|Number of paging levels|4|
|Entries per table|512|
|Index range|0–511|
|Individual entry size|8 bytes / 64 bits|
|Individual table size|4,096 bytes|
|Standard page size|4,096 bytes|
|Page size in hexadecimal|`0x1000`|
|Minimum offset|`0x000`|
|Maximum offset|`0xFFF`|
|Possible virtual pages|\(2^{36}\)|
|Possible virtual byte addresses|\(2^{48}\)|
|Total canonical address capacity|256 TiB|
|Lower canonical half|128 TiB|
|Theoretical flat page table size|512 GiB|
|NX bit position|63|
|NXE bit position|11|
|Page fault vector|14 / `0x0E`|
|Linux SIGSEGV number|11|

# 3. Process memory regions

Typical permissions on modern Linux systems with DEP enabled.

| Region       | Contents                                           | Read | Write | Execute | Effective NX |
| ------------ | -------------------------------------------------- | :--: | :---: | :-----: | :----------: |
| Stack        | Local variables, saved registers, return addresses |  R   |   W   |    —    |      1       |
| Heap         | Dynamically allocated memory                       |  R   |   W   |    —    |      1       |
| `.text`      | Machine instructions                               |  R   |   —   |    X    |      0       |
| `.rodata`    | Constants and string literals                      |  R   |   —   |    —    |      1       |
| `.data`      | Initialised globals and statics                    |  R   |   W   |    —    |      1       |
| `.bss`       | Initially zeroed globals and statics               |  R   |   W   |    —    |      1       |
| Library code | Shared library instructions                        |  R   |   —   |    X    |      0       |
| Library data | Shared library writable data                       |  R   |   W   |    —    |      1       |

### C variable placement

|C declaration|Typical location|
|---|---|
|`int a = 10;` global|`.data`|
|`int a;` global|`.bss`|
|`int a = 0;` global|`.bss`|
|`const int a = 10;` global|`.rodata`|
|`static int a = 10;`|`.data`|
|`static int a;`|`.bss`|
|`int a = 10;` local|Stack or register|
|`char buf[16];` local|Stack|
|`char *s = "Hello";` local|Pointer on stack or register, literal in `.rodata`|
|`int *p = malloc(500);` local|Pointer on stack or register, allocation in dynamic memory|
|`void function(void)`|`.text`|

Compiler optimisations, linker decisions and runtime mappings can change these placements.

# 4. Virtual address anatomy

Example virtual address:

`0x0000555555605123`

|Bits|Width|Component|Responsibility|Example|
|---|--:|---|---|---|
|63–48|16|Sign extension|Copies bit 47|`0x0000`|
|47–39|9|PML4 index|Select PML4E|170|
|38–30|9|PDPT index|Select PDPTE|341|
|29–21|9|PD index|Select PDE|171|
|20–12|9|PT index|Select PTE|5|
|11–0|12|Offset|Select byte inside frame|`0x123`|

### Two ways to remember the structure

|Sign extension|VPN|Offset|
|:-:|:-:|:-:|
|16 bits|36 bits|12 bits|
|4 hex digits|9 hex digits|3 hex digits|
|`0000`|`555555605`|`123`|

|Sign extension|PML4|PDPT|PD|PT|Offset|
|:-:|:-:|:-:|:-:|:-:|:-:|
|16|9|9|9|9|12|

\[ 64=16+9+9+9+9+12 \]

### Canonical addressing

|Bit 47|Bits 63–48|Address range|
|---|---|---|
|0|`0x0000`|Lower canonical half|
|1|`0xFFFF`|Upper canonical half|

> [!important]  
> The upper 16 bits are determined by bit 47. They do not provide additional independent address information.

# 5. Index vs entry vs table

This is one of the most important distinctions.

|Component|Size|Meaning|
|---|--:|---|
|Index|9 bits|Numerical position inside a table|
|Entry|64 bits|Stored address information and control flags|
|Table|4,096 bytes|Collection of 512 entries|
|Physical data frame|4,096 bytes|Physical storage for mapped data|
|Offset|12 bits|Byte position within a page|

### C analogy

```
uint64_t table[512];
```

|Expression|Meaning|
|---|---|
|`table`|Entire table|
|`5`|Index|
|`&table[5]`|Address of selected entry|
|`table[5]`|Value stored inside selected entry|
|`sizeof(table[5])`|8 bytes|
|`sizeof(table)`|4,096 bytes|

### Why exactly 9 bits?

\[ 4096\div8=512 \]\[ 2^9=512 \]

# 6. Four-level paging hierarchy

|Level|Table|Entry|Base supplied by|Selected entry supplies|
|--:|---|---|---|---|
|4|PML4|PML4E|CR3|PDPT base|
|3|PDPT|PDPTE|PML4E|PD base|
|2|PD|PDE|PDPTE|PT base|
|1|PT|PTE|PDE|Physical frame base|
|—|Physical frame|Byte|PTE|Actual data at offset|

### Address range covered by each entry

|Entry|Coverage|Number of 4 KiB pages|
|---|--:|--:|
|PML4E|512 GiB|134,217,728|
|PDPTE|1 GiB|262,144|
|PDE|2 MiB|512|
|PTE|4 KiB|1|

### Why multilevel paging exists

|Question|Answer|
|---|---|
|Why avoid a single flat page table?|It would require 512 GiB to cover every possible 48-bit virtual page|
|Why use four levels?|Divide the 36-bit VPN into four 9-bit indices|
|What is the benefit?|Lower-level tables can be allocated only where required|
|Can consecutive virtual pages map to distant frames?|Yes|
|Can different processes share physical pages?|Yes|
|Does every virtual page require an allocated physical frame?|No|

# 7. Where everything is stored

|Component|Storage location|
|---|---|
|CR2|CPU register|
|CR3|CPU register|
|IA32_EFER|CPU register|
|RIP|CPU register|
|RSP|CPU register|
|RBP|CPU register|
|MMU|CPU hardware|
|TLB|CPU hardware cache|
|PML4|RAM|
|PDPT|RAM|
|PD|RAM|
|PT|RAM|
|Paging entries|Inside their respective tables in RAM|
|NX bit|Paging entries and cached permission information|
|Physical data frames|RAM|
|IDT|Memory managed by the kernel|
|IDTR|CPU register|

# 8. Important CPU registers

|Register|Full name|Responsibility|
|---|---|---|
|`RIP`|Instruction Pointer|Identifies instruction location|
|`RSP`|Stack Pointer|Identifies the current stack top|
|`RBP`|Base Pointer|Commonly used as a stack frame reference|
|`CR0`|Control Register 0|Controls fundamental processor features, including paging|
|`CR2`|Control Register 2|Records the faulting linear address after a page fault|
|`CR3`|Control Register 3|Provides the physical root page table base|
|`CR4`|Control Register 4|Controls additional processor and paging features|
|`IA32_EFER`|Extended Feature Enable Register|Controls extended CPU features, including NXE|
|`IDTR`|Interrupt Descriptor Table Register|Holds the IDT base address and limit|

### Most important distinction

|Register|Question it answers|
|---|---|
|CR3|Where does translation begin?|
|CR2|Which address caused the page fault?|
|EFER|Which extended CPU features are enabled?|
|RIP|Where is instruction execution occurring?|
|IDTR|Where is the exception descriptor table?|

# 9. Anatomy of a 64-bit PTE

Simplified layout for a present 4 KiB x86-64 page mapping.

|Bit|Name|Purpose|
|---|---|---|
|63|NX / XD|Execution restriction|
|62–52|Various|Optional features and software fields|
|51–12|Physical frame address|Physical frame base, subject to supported address width|
|11–9|Available|Operating system information|
|8|G|Global translation|
|7|PAT|Page attribute table selection|
|6|D|Dirty|
|5|A|Accessed|
|4|PCD|Page-level cache disable|
|3|PWT|Page-level write-through|
|2|U/S|User or supervisor|
|1|R/W|Read/write permission|
|0|P|Present|

### Important flag values

|Flag|0|1|
|---|---|---|
|NX|No execution restriction from this entry|Execution prohibited|
|R/W|Read-only for ordinary user access|Writing permitted by this entry|
|U/S|Supervisor only|User access permitted by this entry|
|P|Non-present|Present|
|A|Access not recorded|Access recorded|
|D|Write not recorded|Write recorded|

> [!important]  
> A virtual address and a PTE are two separate 64-bit values.
> 
> The virtual address contains indices and an offset.
> 
> The PTE contains physical frame information and control flags.

# 10. Complete address translation example

Our original example throughout the entire lesson.

|Property|Value|
|---|---|
|Virtual address|`0x0000555555605123`|
|Virtual page base|`0x0000555555605000`|
|VPN|`0x555555605`|
|Page offset|`0x123`|
|PML4 index|170|
|PDPT index|341|
|PD index|171|
|PT index|5|
|CR3 root base|`0x1000`|
|Physical frame base|`0xF0000`|
|Final physical address|`0xF0123`|
|Actual byte|`0xAA`|
|Permissions|`RW-`|

### Complete page table walk

|Level|Table base|Index|Entry physical address|Stored 64-bit value|Extracted base|
|---|---|--:|---|---|---|
|PML4|`0x1000`|170|`0x1550`|`0x6007`|`0x6000`|
|PDPT|`0x6000`|341|`0x6AA8`|`0x7007`|`0x7000`|
|PD|`0x7000`|171|`0x7558`|`0x8007`|`0x8000`|
|PT|`0x8000`|5|`0x8028`|`0x80000000000F0007`|`0xF0000`|

### Entry address calculations

|Entry|Calculation|Result|
|---|---|---|
|PML4E|`0x1000 + 170 × 8`|`0x1550`|
|PDPTE|`0x6000 + 341 × 8`|`0x6AA8`|
|PDE|`0x7000 + 171 × 8`|`0x7558`|
|PTE|`0x8000 + 5 × 8`|`0x8028`|
|Actual byte|`0xF0000 + 0x123`|`0xF0123`|

### Never confuse these values

|Value|What it actually represents|
|---|---|
|`5`|PT index|
|`0x8000`|Physical base address of the PT|
|`0x8028`|Physical address of the PTE|
|`0x80000000000F0007`|Complete value stored inside the PTE|
|`0xF0000`|Physical frame base extracted from the PTE|
|`0x123`|Original virtual address offset|
|`0xF0123`|Physical address of requested byte|
|`0xAA`|Actual byte stored at that location|

# 11. Essential mathematical formulas

| Purpose              | Formula                                   |
| -------------------- | ----------------------------------------- |
| Table capacity       | \(4096\div8=512\)                         |
| Index possibilities  | \(2^9=512\)                               |
| Offset possibilities | \(2^{12}=4096\)                           |
| Virtual pages        | \(2^{36}\)                                |
| Address capacity     | \(2^{48}\)                                |
| VPN size             | \(48-12=36\)                              |
| Entry address        | $(\text{Table Base}+\text{Index}\times8)$ |
| Physical address     | $\text{Frame Base}+\text{Offset}$         |
| Virtual address      | $\text{Page Base}+\text{Offset}$          |
| Physical frame base  | $(\text{PFN}\times4096)$                  |

### Bit extraction cheat sheet

|Component|Expression|
|---|---|
|PML4 index|`(VA >> 39) & 0x1FF`|
|PDPT index|`(VA >> 30) & 0x1FF`|
|PD index|`(VA >> 21) & 0x1FF`|
|PT index|`(VA >> 12) & 0x1FF`|
|Offset|`VA & 0xFFF`|
|VPN for 48-bit addressing|`(VA >> 12) & 0xFFFFFFFFF`|
|Virtual page base|`VA & ~0xFFF`|
|NX flag|`(entry >> 63) & 1`|
|Present flag|`entry & 1`|
|R/W flag|`(entry >> 1) & 1`|
|U/S flag|`(entry >> 2) & 1`|

# 12. DEP, NX and NXE

|Concept|Responsibility|
|---|---|
|DEP|Prevent execution from non-executable memory|
|NX|Paging-entry execution restriction|
|NXE|Enables processor support for NX enforcement|
|W^X|Security policy intended to prevent simultaneous write and execute permissions|
|EFER.NXE|Bit 11 of IA32_EFER|
|NX bit|Bit 63 of applicable paging entries|
|EFER MSR identifier|`0xC0000080`|
|Who enables NXE?|Operating system kernel|
|Who configures page permissions?|Operating system kernel|
|Who enforces permissions?|CPU hardware|

### NXE vs NX

|NXE|NX|Result|
|:-:|:-:|---|
|0|0|NX protection disabled|
|0|1|Reserved bit in a present entry|
|1|0|No NX restriction from this entry|
|1|1|Execution prohibited|

### Effective NX calculation

$[ NX_{\text{effective}}= NX_{\text{PML4E}}\lor NX_{\text{PDPTE}}\lor NX_{\text{PDE}}\lor NX_{\text{PTE}} ]$

| PML4E | PDPTE | PDE | PTE | Effective NX | Execution  |
| :---: | :---: | :-: | :-: | :----------: | ---------- |
|   0   |   0   |  0  |  0  |      0       | Permitted  |
|   0   |   0   |  0  |  1  |      1       | Prohibited |
|   0   |   0   |  1  |  0  |      1       | Prohibited |
|   0   |   1   |  0  |  0  |      1       | Prohibited |
|   1   |   0   |  0  |  0  |      1       | Prohibited |
|   1   |   1   |  1  |  1  |      1       | Prohibited |

### Permission combination rules

For ordinary user-mode accesses in the simplified paging model:

|Permission|Combination|Requirement|
|---|---|---|
|NX|OR|All NX bits must be 0 for execution|
|R/W|AND|All R/W bits must be 1 for writing|
|U/S|AND|All U/S bits must be 1 for user access|
|Present|AND|All required entries must be present|

# 13. CPU memory access types

|Operation|Example|Permission|
|---|---|---|
|Data read|`mov rax, [rsp]`|Read|
|Data write|`mov [rsp], rax`|Write|
|Instruction fetch|CPU fetches instruction at RIP|Execute|

### Same address, different operations

Assuming a present user-accessible `RW-` mapping.

| Requested operation            | Result          |
| ------------------------------ | --------------- |
| Read `0xAA`                    | Allowed         |
| Write a new byte               | Allowed         |
| Fetch an instruction           | Prohibited      |
| Store valid machine-code bytes | Allowed as data |
| Execute those stored bytes     | Prohibited      |

> [!important]  
> The CPU distinguishes the requested access type. It does not need to determine whether the stored bytes represent meaningful instructions before enforcing NX.

# 14. TLB and CPU caches

|Component|What it stores|
|---|---|
|TLB|Address translations and relevant permissions|
|iTLB|Instruction address translations|
|dTLB|Data address translations|
|Instruction cache|Machine instruction bytes|
|Data cache|Program data|
|Paging-structure cache|Intermediate paging information|
|RAM|Paging structures and resident program data|

### TLB hit vs miss

| Operation             | TLB Hit  | Complete uncached TLB Miss |
| --------------------- | :------: | :------------------------: |
| PML4E read            |    0     |             1              |
| PDPTE read            |    0     |             1              |
| PDE read              |    0     |             1              |
| PTE read              |    0     |             1              |
| Permission check      | Required |          Required          |
| NX enforcement        | Required |          Required          |
| Requested data read   |    1     |             1              |
| Total memory accesses |    1     |             5              |

These are conceptual memory accesses. CPU caches can prevent actual RAM accesses.

|Question|Answer|
|---|---|
|Does the TLB store `0xAA`?|No|
|Does the TLB store the translation?|Yes|
|Does it cache permission information?|Yes|
|Does a TLB hit skip the full page walk?|Yes|
|Does a TLB hit skip NX enforcement?|No|
|Can one translation serve all 4,096 offsets?|Yes|
|What happens when permissions change?|The OS must ensure stale cached translations are invalidated as required|

# 15. Page fault exception

|Property|Value|
|---|---|
|Exception name|Page Fault|
|Abbreviation|`#PF`|
|Exception vector|14|
|Hexadecimal vector|`0x0E`|
|Generated by|CPU hardware|
|Faulting linear address|CR2|
|Additional information|Page-fault error code|
|Conventional handler lookup|IDT entry 14|
|Handled by|Operating system kernel|
|User-mode privilege level|Ring 3|
|Kernel-mode privilege level|Ring 0|

### Types of page fault

|Type|Meaning|Example|
|---|---|---|
|Non-present fault|Required mapping is absent|Demand paging|
|Protection fault|Requested access violates permissions|NX violation|
|Reserved-bit fault|Invalid reserved bit in a paging entry|Invalid paging configuration|
|Copy-on-write fault|OS intentionally write-protects a shared page|Private page allocation on write|

> [!important]  
> A page fault does not automatically mean a process will terminate. Many page faults are normal and recoverable.

# 16. Page-fault error code

|Bit|Name|0|1|
|--:|---|---|---|
|0|P|Non-present|Protection violation|
|1|W/R|Read-type access|Write|
|2|U/S|Supervisor|User|
|3|RSVD|No reserved-bit violation|Reserved-bit violation|
|4|I/D|Data access|Instruction fetch|
|5|PK|No protection-key violation|Protection-key violation|
|6|SS|Ordinary access|Shadow-stack access|
|15|SGX|Ordinary fault|SGX-related fault|

Additional bits depend on supported processor features.

### Common simplified user-mode error codes

|Error code|Binary|Meaning|
|---|---|---|
|`0x04`|`00100`|Read from non-present page|
|`0x05`|`00101`|Read protection violation|
|`0x06`|`00110`|Write to non-present page|
|`0x07`|`00111`|Write protection violation|
|`0x14`|`10100`|Instruction fetch from non-present page|
|**`0x15`**|**`10101`**|**Instruction-fetch protection violation**|

### Our NX violation example

|Bit|Flag|Value|Reason|
|--:|---|:-:|---|
|4|I/D|1|Instruction fetch|
|3|RSVD|0|No reserved-bit violation|
|2|U/S|1|User mode|
|1|W/R|0|No write operation|
|0|P|1|Protection violation|

                            $[ 10101_2=21_{10}=0x15 ]$

# 17. IDT and exception handling

|Term|Meaning|
|---|---|
|IDT|Interrupt Descriptor Table|
|IDTR|Register holding IDT base and limit|
|Exception vector|Number identifying an exception|
|Exception handler|Kernel routine responsible for handling an exception|
|Execution context|Saved information required to resume interrupted execution|
|Ring 3|Ordinary user-mode execution|
|Ring 0|Privileged kernel-mode execution|

### Important x86 exception vectors

|Vector|Hex|Exception|Meaning|
|--:|---|---|---|
|0|`0x00`|`#DE`|Divide error|
|1|`0x01`|`#DB`|Debug|
|3|`0x03`|`#BP`|Breakpoint|
|6|`0x06`|`#UD`|Invalid opcode|
|8|`0x08`|`#DF`|Double fault|
|12|`0x0C`|`#SS`|Stack-segment fault|
|13|`0x0D`|`#GP`|General protection fault|
|**14**|**`0x0E`**|**`#PF`**|**Page fault**|
|21|`0x15`|`#CP`|Control-protection exception|

# 18. Linux signal handling

|Term|Meaning|
|---|---|
|`SIGSEGV`|Segmentation violation signal|
|Signal number|11 on Linux x86-64|
|`SEGV_MAPERR`|Address not mapped|
|`SEGV_ACCERR`|Invalid permissions for mapped memory|
|`SIGILL`|Illegal instruction|
|`SIGABRT`|Process abort|
|`SIGTRAP`|Trace or breakpoint trap|
|Core dump|Saved process state for post-mortem debugging|

### Common fault outcomes

|Situation|Typical Linux response|
|---|---|
|Valid demand-paging fault|Establish mapping and resume|
|Valid copy-on-write fault|Create private mapping and resume|
|Unmapped invalid address|`SIGSEGV / SEGV_MAPERR`|
|Write to a protected read-only page|`SIGSEGV / SEGV_ACCERR`|
|NX instruction-fetch violation|`SIGSEGV / SEGV_ACCERR`|
|Invalid machine instruction|`SIGILL`|
|Unhandled SIGSEGV|Process termination, potentially a core dump|

# 19. Complete execution chain — Step-by-step revision

This is the single most important table for revising everything together.

|Step|Component|What happens|
|--:|---|---|
|1|CPU|Supports NX functionality|
|2|Kernel|Enables `EFER.NXE`|
|3|Compiler and linker|Organise program sections and segments|
|4|Kernel and loader|Establish virtual memory mappings|
|5|Kernel|Manages paging structures and permissions|
|6|CR3|Receives root physical table base|
|7|CPU|Requests a data access or instruction fetch|
|8|Virtual address|Identifies the requested logical byte|
|9|VPN|Identifies the virtual page|
|10|Offset|Identifies the byte position|
|11|MMU|Checks translation caches|
|12|TLB hit|Reuses cached translation and permissions|
|13|TLB miss|Initiates required page table walk|
|14|CR3|Supplies PML4 base|
|15|PML4 index|Selects PML4E|
|16|PML4E|Supplies PDPT base|
|17|PDPT index|Selects PDPTE|
|18|PDPTE|Supplies PD base|
|19|PD index|Selects PDE|
|20|PDE|Supplies PT base|
|21|PT index|Selects PTE|
|22|PTE|Supplies physical frame base|
|23|MMU|Determines effective permissions|
|24|TLB|Can cache translation and permissions|
|25|MMU|Combines frame base with original offset|
|26|CPU|Enforces requested access permissions|
|27|Permitted access|Reads, writes or fetches instructions|
|28|NX violation|Instruction execution prohibited|
|29|CPU|Raises `#PF`|
|30|CR2|Records faulting linear address|
|31|Error code|Describes reason for fault|
|32|Vector 14|Identifies page fault exception|
|33|IDT|Identifies conventional exception handler|
|34|CPU|Saves relevant execution context|
|35|CPU|Transfers control to kernel|
|36|Kernel|Investigates fault|
|37|Recoverable fault|Resolves issue and resumes execution|
|38|Unresolved NX violation|Delivers `SIGSEGV`|
|39|Signal information|Indicates `SEGV_ACCERR`|
|40|Default action|Terminates process|
|41|Core dump|May be generated if configured|

The table describes conceptual dependencies. TLB hits skip the page walk, and permitted accesses skip the exception-handling path. Hardware may perform several operations concurrently.

# 20. Common misconceptions

|Misconception|Correct understanding|
|---|---|
|One virtual address contains 4,096 bytes|One virtual address identifies one byte|
|A virtual page is another physical copy|It represents a range of logical addresses|
|A 9-bit index is a physical address|It selects an entry|
|A page table is 64 bits|An individual entry is 64 bits|
|CR3 performs calculations|The MMU performs translation|
|CR3 contains the requested data address|CR3 provides the root table base|
|The PTE address is the final data address|The PTE contains the frame mapping|
|The offset changes during translation|The offset remains unchanged|
|NX is stored inside the virtual address|NX is stored in paging entries|
|Only the final PTE controls execution|All applicable paging levels contribute|
|Writable memory is automatically executable|Write and execute permissions are separate|
|Only `.text` can execute|Any appropriately executable mapping can execute|
|TLB stores actual program bytes|TLB stores translations and permissions|
|Every access requires four table reads|Cached translations avoid repeated walks|
|TLB hits bypass DEP|Cached permissions remain enforced|
|NX prevents reading and writing|NX restricts instruction fetching|
|Every page fault is fatal|Many page faults are recoverable|
|CR2 stores the physical fault address|CR2 stores the faulting linear address|
|CPU directly sends SIGSEGV|Linux generates the signal|
|CPU directly terminates the process|The kernel manages the process response|
|DEP prevents memory corruption|DEP restricts execution from protected pages|

---

# 21. Thirty-second revision table

**If you return to this topic after six months, read this table first.**

|Component|Remember in one sentence|
|---|---|
|Virtual address|Which logical byte?|
|Virtual page|Which group of 4,096 logical bytes?|
|VPN|Which virtual page?|
|Index|Which entry inside the table?|
|CR3|Where does translation start?|
|PML4E|Where is the PDPT?|
|PDPTE|Where is the PD?|
|PDE|Where is the PT?|
|PTE|Where is the physical frame?|
|Offset|Which exact byte inside that frame?|
|MMU|Who translates and checks permissions?|
|TLB|How are repeated translations accelerated?|
|EFER.NXE|Is NX functionality enabled?|
|NX|Is instruction execution prohibited?|
|RIP|Where is the instruction located?|
|DEP|Prevent execution from protected data pages|
|`#PF`|Hardware reports a paging violation|
|CR2|Which address caused the fault?|
|Error code|Why did the fault happen?|
|IDT|Where is the conventional exception handler?|
|Kernel|Can the fault be resolved?|
|SIGSEGV|Linux reports an unresolved invalid memory access|
|SEGV_ACCERR|The mapping exists, but permissions were violated|

> [!summary] The entire concept in one paragraph  
> The operating system establishes virtual memory mappings, configures paging permissions and enables NX functionality through EFER.NXE. CR3 supplies the physical root page table address. The MMU uses the virtual address's four 9-bit indices to navigate paging structures, obtain the physical frame base and determine effective permissions. The original 12-bit offset identifies the requested byte within that frame. The TLB caches translations and permissions to accelerate subsequent accesses. If an instruction fetch violates NX protection, the CPU raises a page fault, records the faulting address in CR2 and supplies an error code. The kernel investigates the exception and normally delivers SIGSEGV for an unresolved user-mode execution permission violation.

