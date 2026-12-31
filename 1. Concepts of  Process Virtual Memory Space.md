
**Topics covered**

- Process virtual address space
- Process memory layout
- High and low virtual addresses
- Memory regions and their responsibilities
    - Stack
    - Heap
    - `.text`
    - `.data`
    - `.rodata`
    - `.bss`
    - Shared libraries
- Read, write and execute permissions
- Virtual pages and page boundaries
- Anatomy of a virtual address
- Linker and section placement
- Page-level permission enforcement
- Virtual Page Number (VPN)
- VPN decomposition (9–9–9–9)
- Four-level paging hierarchy
- 64-bit Page Table Entry (PTE) structure
- Page table control flags
- NX bit fundamentals
- Higher-level paging permissions
- Effective NX calculation

**Learning objective:** Understand how a process's virtual memory is organised and protected.

---

Data is physically stored in memory, while virtual addresses provide a logical representation of its location within a process’s virtual address space. Through the paging mechanism, a virtual address is divided into multiple indices and a page offset, which collectively allow the Memory Management Unit (MMU) to navigate the page table hierarchy and locate the corresponding physical memory address. This abstraction enables the operating system to manage physical memory efficiently, enforce access permissions, maintain process isolation and restrict applications from directly accessing physical memory.
# Process Virtual Memory Space

```mermaid
flowchart TD
    A["One Process"]
    B["Virtual Address Space"]
    C["Stack"]
    D["Heap"]
    E[".data"]
    F[".text"]

    A --> B
    B --> C & D & E & F

    C --> G["Page 1<br/>4096 bytes"]
    C --> H["Page 2<br/>4096 bytes"]
    C --> I["Page 3<br/>4096 bytes"]

    G --> J["4096 individual<br/>virtual byte addresses"]

    style C fill:#843939,color:#fff
    style D fill:#843939,color:#fff
    style E fill:#843939,color:#fff
    style F fill:#176b46,color:#fff
    style G fill:#24558a,color:#fff
    style H fill:#24558a,color:#fff
    style I fill:#24558a,color:#fff
```

### Region Executable Permission 

| Region    | Read | Write | Execute |
| --------- | :--: | :---: | :-----: |
| `.text`   |  1   |   0   |    0    |
| `.data`   |  1   |   1   |    0    |
| `.rodata` |  1   |   0   |    0    |
| `.bss`    |  1   |   1   |    0    |
| Heap      |  1   |   1   |    0    |
| Stack     |  1   |   1   |    0    |
**The data each region holds:**

|Region|What it holds|
|---|---|
|`.text`|Compiled machine instructions|
|`.rodata`|Read-only constants and string literals|
|`.data`|Non-zero initialised global and static variables|
|`.bss`|Uninitialised or zero-initialised global and static variables|
|Heap|Dynamically allocated memory (`malloc`, `calloc`, etc.)|
|Stack|Local variables, saved registers, return addresses and some function arguments|
|Memory mappings|Shared libraries, mapped files and anonymous mappings|
**==🟢Example how data store in a process virtual memory space :** 
```c
// .data
int a = 10;
int b = 20;
```

```mermaid
flowchart TD
    A["One process"]
    B["One virtual address space"]
    C[".text"]
    D[".data"]
    E["Heap"]
    F["Stack"]
    G["Variable a<br/>4 bytes"]
    H["Variable b<br/>4 bytes"]
    I["0x403000"]
    J["0x403001"]
    K["0x403002"]
    L["0x403003"]

    A --> B
    B --> C & D & E & F
    D --> G & H
    G --> I & J & K & L

    style D fill:#236b91,color:#fff
    style G fill:#236b91,color:#fff
    style H fill:#167448,color:#fff
```

## Anatomy of a virtual address space

- **One process** → One virtual address space (typically).
- **One virtual address space** → Many virtual pages.
- **One virtual page** → `0x1000` bytes (4 KiB, assuming standard pages).
- **One virtual address** → One byte.

| Virtual page | Address range     | Size       |
| ------------ | ----------------- | ---------- |
| Page 1       | `0x0000 – 0x0FFF` | 4096 bytes |
| Page 2       | `0x1000 – 0x1FFF` | 4096 bytes |
| Page 3       | `0x2000 – 0x2FFF` | 4096 bytes |
| Page 4       | `0x3000 – 0x3FFF` | 4096 bytes |
## Anatomy of a virtual address in a page

>A virtual address is **64 bits wide**, numbered from bit `0` to bit `63`.
>However, in 4-level paging, only 48 bits carry independent address information.

The upper 16 bits are determined by bit 47.
- If bit 47 = `0`, upper 16 bits = `0x0000`.
- If bit 47 = `1`, upper 16 bits = `0xFFFF`.
This is called **canonical addressing**.

| Bits  | Component        | Purpose                              |
| ----- | ---------------- | ------------------------------------ |
| 63–48 | Sign extension   | Canonical addressing                 |
| 47–12 | VPN (36 bits)    | Identifies the virtual page          |
| 11–0  | Offset (12 bits) | Identifies the byte within that page |

For example, take `0x00007FFFFFFFDEA0`.
- **Sign extension:** `0000`
- **VPN:** `7FFFFFFFD`
- **Offset:** `EA0`

Therefore:
- Page starts at `0x00007FFFFFFFD000`
- Page ends at `0x00007FFFFFFFDFFF`
- Target byte is at offset `0xEA0` inside that page.

## How linker stores different section data in virtual address space?


The **linker** determines how program sections are arranged, considering their sizes, alignment requirements and permissions. Suppose we have three small sections.

|Section|Size|Permissions|
|---|--:|---|
|`.text`|1000 bytes|R-X|
|`.rodata`|500 bytes|R--|
|`.data`|300 bytes|RW-|
A possible layout with separate permissions would be:

```mermaid
flowchart TB
    subgraph P1["Page 1 — R-X — 4096 bytes"]
        A[".text — 1000 bytes"]
        B["Remaining space"]
    end
    subgraph P2["Page 2 — R-- — 4096 bytes"]
        C[".rodata — 500 bytes"]
        D["Remaining space"]
    end
    subgraph P3["Page 3 — RW- — 4096 bytes"]
        E[".data — 300 bytes"]
        F["Remaining space"]
    end

    P1 --- P2 --- P3

    style A fill:#176b46,color:#fff
    style C fill:#826518,color:#fff
    style E fill:#843939,color:#fff
```

Even though all three sections together occupy only 1800 bytes, they may occupy separate pages because they require different permissions.

However, sections with compatible permissions can share a page, such as `.data` and `.bss`.

### **Permissions apply to an entire page (4096 bytes).** 

The sequence is:

1. **Compiler** groups code and data into sections.
2. **Linker** arranges sections into segments according to their required permissions.
3. **OS loader** maps those segments into virtual memory pages with appropriate permissions.
4. **CPU** enforces those permissions.

| Page   | Contents        | Permissions |
| ------ | --------------- | ----------- |
| Page 1 | `.text`         | `R-X`       |
| Page 2 | `.rodata`       | `R--`       |
| Page 3 | `.data`, `.bss` | `RW-`       |
## VPN Decomposition (9–9–9–9)



|Sign extension|VPN|Offset|
|---|---|---|
|16 bits|36 bits|12 bits|

Now we simply break down that 36-bit VPN further.

| Sign extension | PML4   | PDPT index | PD (page directory index) | PT (Page Table index) | Offset  |
| -------------- | ------ | ---------- | ------------------------- | --------------------- | ------- |
| 16 bits        | 9 bits | 9 bits     | 9 bits                    | 9 bits                | 12 bits |

Because:

$36 = 9 + 9 + 9 + 9$ 

The CPU uses these indices to navigate the page tables.

```mermaid
flowchart TD
    A["Virtual address"]
    B["CR3<br/>Root page table address"]
    C["PML4"]
    D["PDPT"]
    E["Page Directory"]
    F["Page Table"]
    G["Page Table Entry<br/>Physical frame + permissions"]
    H["Physical memory page"]

    A --> C
    B --> C
    C -->|"9-bit index"| D
    D -->|"9-bit index"| E
    E -->|"9-bit index"| F
    F -->|"9-bit index"| G
    G --> H

    style G fill:#a06b16,color:#fff
    style H fill:#176b46,color:#fff
```


### Why divide it?

Imagine finding a particular book in a massive library.

|Component|Analogy|
|---|---|
|PML4 index|Which building?|
|PDPT index|Which floor?|
|PD index|Which bookshelf?|
|PT index|Which book?|
|Offset|Which byte inside the book?|

Each 9-bit index can represent **512 different choices**.
$\[ 2^9 = 512 \]$

```mermaid
flowchart TD
    A["36-bit VPN"]
    B["First 9 bits<br/>Select building"]
    C["Next 9 bits<br/>Select floor"]
    D["Next 9 bits<br/>Select bookshelf"]
    E["Last 9 bits<br/>Select book"]
    F["12-bit offset<br/>Select byte inside book"]

    A --> B --> C --> D --> E --> F

    style A fill:#7048a8,color:#fff
    style B fill:#24558a,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#24558a,color:#fff
    style E fill:#24558a,color:#fff
    style F fill:#176b46,color:#fff
```

**All four indices together identify one virtual page.**


## Page Table (PT) Entry internals

On x86-64, a normal page table entry is 64 bits wide.
It contains both the physical page frame address and various control flags.
### Simplified 64-bit PTE structure

|Bit|Name|Purpose|
|---|---|---|
|**63**|**NX**|**Disable instruction execution**|
|62–52|Various|Additional control and software fields|
|51–12|Physical frame|Physical page address, subject to CPU address width|
|11–9|Available|OS-managed information|
|8|G|Global|
|7|PAT|Page attribute table|
|6|D|Dirty|
|5|A|Accessed|
|4|PCD|Cache disable|
|3|PWT|Write-through|
|2|U/S|User or supervisor|
|1|R/W|Read/write|
|0|P|Present|
==🔴Bit 63 is the NX bit when the processor's execute-disable capability is enabled.==
## NX bit (Most Important)

**The CPU considers permissions across the entire paging hierarchy when determining whether execution is allowed**

|NX value|Meaning|
|---|---|
|`0`|Execution is permitted by this entry|
|`1`|Execution is prohibited|

Notice the inverted logic.
NX literally means **No Execute**.
### Example page permissions

Assuming present, user-accessible pages and permissive upper-level entries:

|Region|Present|R/W|U/S|NX|
|---|--:|--:|--:|--:|
|`.text`|1|0|1|0|
|`.rodata`|1|0|1|1|
|Stack|1|1|1|1|
|Heap|1|1|1|1|

One subtle detail is that NX can also be set in higher-level paging entries. The CPU combines permissions across the paging hierarchy.

If any applicable entry prohibits execution, execution is prohibited for that translation.

### NX bit fort four-level paging hierarchy 

|Level|Table|Entry name|Entry size|
|---|---|---|--:|
|4|PML4|PML4E|64 bits|
|3|PDPT|PDPTE|64 bits|
|2|Page Directory|PDE|64 bits|
|1|Page Table|PTE|64 bits|
**Every level has its own entries.** Each table contains 512 (2^9) entries, each 64 bits wide.

```mermaid 
flowchart TD
    A["CR3"]
    B["PML4E — 64 bits<br>Next table address + flags"]
    C["PDPTE — 64 bits<br>Next table address + flags"]
    D["PDE — 64 bits<br>Next table address + flags"]
    E["PTE — 64 bits<br>Physical frame address + flags"]
    F["Physical Page — 4096 bytes"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    style B fill:#24558a,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#24558a,color:#fff
    style E fill:#176b46,color:#fff
    style F fill:#7048a8,color:#fff
```

#### Why does this matter for DEP?

Higher-level entries also contain permission flags, including NX.

Suppose the CPU encounters these entries during a page table walk.

|Entry|NX bit|Execution restriction|
|---|:-:|---|
|PML4E|0|No|
|PDPTE|0|No|
|PDE|**1**|**Yes**|
|PTE|0|No|
```mermaid
flowchart TD
    A["VPN — 36 bits"]
    A --> B["PML4 Index — 9 bits"]
    A --> C["PDPT Index — 9 bits"]
    A --> D["PD Index — 9 bits"]
    A --> E["PT Index — 9 bits"]

    B --> F["PML4E — 64 bits<br/>NX = 0"]
    C --> G["PDPTE — 64 bits<br/>NX = 0"]
    D --> H["PDE — 64 bits<br/>NX = 1"]
    E --> I["PTE — 64 bits<br/>NX = 0"]

    F --> J["Effective NX = 1"]
    G --> J
    H --> J
    I --> J

    J --> K["Entire 4096-byte page<br/>Non-executable"]

    style A fill:#7048a8,color:#fff
    style H fill:#a33c3c,color:#fff
    style J fill:#a33c3c,color:#fff
    style K fill:#a33c3c,color:#fff
```
**Final result → Execution prohibited.**

Assuming four-level paging, 4 KiB pages and NX enabled:

- One VPN identifies one virtual page.
- One VPN contains four 9-bit indices.
- Each index selects one 64-bit entry.
- Each selected entry contains its own NX bit.
- Four NX bits participate in determining execution permission.
- If **any one** is `1`, the entire page is non-executable.

$\[ NX_{\text{effective}}=0\lor0\lor1\lor0=1 \]$

**All four NX bits must be zero for execution to be permitted by NX.**