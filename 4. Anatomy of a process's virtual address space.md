**Topics covered**

- Process memory visualisation
- Virtual memory regions
- Multiple virtual pages within a region
- Individual byte addresses within a page
- Virtual address decomposition
- Binary and hexadecimal address representation
- Sign extension
- VPN and page offset extraction
- Relationship between indices, entries and tables
- Physical RAM layout of paging structures
- Complete four-level page table walk
- MMU address translation
- Physical address of a PTE
- Physical frame base stored inside a PTE
- Extraction of physical addresses and permission flags
- Final physical byte location
- Internal structure of a selected 64-bit PTE
- Effective execution permission calculation
- Translation Lookaside Buffer (TLB)
- TLB performance fundamentals
- Active recall and self-assessment

**Learning objective:** Trace an individual byte from a process's virtual address space to its physical memory location.
# 1. Anatomy of a process's virtual address space

```mermaid
flowchart TD
    A["One Process"]
    B["Virtual Address Space"]

    A --> B

    B --> C["Stack · RW-"]
    B --> D["Shared Libraries"]
    B --> E["Heap · RW-"]
    B --> F[".data and .bss · RW-"]
    B --> G[".text · R-X"]

    E --> H["Virtual Page 1<br/>4096 bytes"]
    E --> I["Virtual Page 2<br/>4096 bytes"]
    E --> J["Virtual Page 3<br/>4096 bytes"]

    H --> K["0x0000555555605000<br/>First byte"]
    H --> L["0x0000555555605123<br/>Selected byte · AA"]
    H --> M["0x0000555555605FFF<br/>Last byte"]

    style A fill:#7048a8,color:#fff
    style B fill:#24558a,color:#fff
    style E fill:#b36b16,color:#fff
    style H fill:#24558a,color:#fff
    style L fill:#167448,color:#fff
```

Each virtual page represents 4,096 individual byte addresses. We have selected one of them.

# 2. Anatomy of the selected virtual address

**Virtual address:** `0x0000555555605123`

```mermaid
flowchart TD
    A["Virtual Address<br/>0x0000555555605123"]

    A --> B["Sign Extension<br/>16 bits"]
    A --> C["VPN<br/>36 bits"]
    A --> D["Page Offset<br/>12 bits"]

    B --> E["0000000000000000"]

    C --> F["PML4 Index<br/>010101010<br/>170"]
    C --> G["PDPT Index<br/>101010101<br/>341"]
    C --> H["PD Index<br/>010101011<br/>171"]
    C --> I["PT Index<br/>000000101<br/>5"]

    D --> J["000100100011<br/>0x123 = 291"]

    style A fill:#7048a8,color:#fff
    style B fill:#444,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#b36b16,color:#fff
    style F fill:#24558a,color:#fff
    style G fill:#24558a,color:#fff
    style H fill:#24558a,color:#fff
    style I fill:#24558a,color:#fff
    style J fill:#b36b16,color:#fff
```

|Component|Bits|Decimal value|
|---|--:|--:|
|Sign extension|16|0|
|PML4 index|9|170|
|PDPT index|9|341|
|PD index|9|171|
|PT index|9|5|
|Offset|12|291|

Remember that these four indices are numerical positions inside their respective tables.

# 3. Relationship between index, table and entry

Let's zoom into the PT index, which is `5`.

```mermaid
flowchart TD
    A["PT Index<br/>000000101 = 5"]
    B["PT Physical Base<br/>0x8000"]

    A --> C["Entry Address Calculation"]
    B --> C

    C --> D["0x8000 + 5 × 8<br/>= 0x8028"]

    subgraph RAM["Physical RAM · Page Table · 4096 bytes"]
        E["Entry 0 · 0x8000 · 64 bits"]
        F["Entry 1 · 0x8008 · 64 bits"]
        G["Entry 2 · 0x8010 · 64 bits"]
        H["Entry 3 · 0x8018 · 64 bits"]
        I["Entry 4 · 0x8020 · 64 bits"]
        J["Entry 5 · 0x8028 · 64 bits"]
        K["..."]
        L["Entry 511 · 0x8FF8 · 64 bits"]
        E --- F --- G --- H --- I --- J --- K --- L
    end

    D --> J

    J --> M["Stored 64-bit Value<br/>0x80000000000F0007"]

    style A fill:#24558a,color:#fff
    style B fill:#7048a8,color:#fff
    style D fill:#b36b16,color:#fff
    style J fill:#167448,color:#fff
    style M fill:#167448,color:#fff
```

 $\boxed{\text{Entry Address}=\text{Table Base}+(\text{Index}\times8)}$ 

# 4. Complete page table walk

This is the most important diagram. Follow the arrows from CR3.
==🟢MMU performs the calculation. CR3 simply provides the initial root table base address.

```mermaid
flowchart TD
    K["Operating System Kernel"]

    subgraph CPU["CPU"]
        CR["CR3<br/>Root Base = 0x1000"]
        MMU["Memory Management Unit"]
    end

    K -->|"Loads root address"| CR
    CR --> MMU

    subgraph VA["Virtual Address Components"]
        A["PML4 Index = 170"]
        B["PDPT Index = 341"]
        C["PD Index = 171"]
        D["PT Index = 5"]
        E["Offset = 0x123"]
    end

    subgraph RAM["Physical Memory · RAM"]

        F["PML4 · 4096 bytes<br/>Base = 0x1000"]
        F1["PML4E · 64 bits<br/>0x1000 + 170 × 8 = 0x1550<br/>NX = 0"]

        G["PDPT · 4096 bytes<br/>Base = 0x6000"]
        G1["PDPTE · 64 bits<br/>0x6000 + 341 × 8 = 0x6AA8<br/>NX = 0"]

        H["PD · 4096 bytes<br/>Base = 0x7000"]
        H1["PDE · 64 bits<br/>0x7000 + 171 × 8 = 0x7558<br/>NX = 0"]

        I["PT · 4096 bytes<br/>Base = 0x8000"]
        I1["PTE · 64 bits<br/>0x8000 + 5 × 8 = 0x8028<br/>NX = 1"]

        J["Physical Data Frame<br/>Base = 0xF0000<br/>4096 bytes"]

        L["Physical Address<br/>0xF0000 + 0x123<br/>= 0xF0123"]

        M["Actual Byte<br/>0xAA"]

        F --> F1
        F1 -->|"Extract base 0x6000"| G
        G --> G1
        G1 -->|"Extract base 0x7000"| H
        H --> H1
        H1 -->|"Extract base 0x8000"| I
        I --> I1
        I1 -->|"Extract frame 0xF0000"| J
        J --> L
        L --> M
    end

    MMU -->|"Start walk"| F

    A -.->|"Select"| F1
    B -.->|"Select"| G1
    C -.->|"Select"| H1
    D -.->|"Select"| I1
    E -.->|"Add offset"| L

    style K fill:#b36b16,color:#fff
    style CR fill:#7048a8,color:#fff
    style MMU fill:#7048a8,color:#fff

    style A fill:#24558a,color:#fff
    style B fill:#24558a,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#24558a,color:#fff
    style E fill:#b36b16,color:#fff

    style F1 fill:#24558a,color:#fff
    style G1 fill:#24558a,color:#fff
    style H1 fill:#24558a,color:#fff
    style I1 fill:#a33c3c,color:#fff

    style J fill:#167448,color:#fff
    style L fill:#167448,color:#fff
    style M fill:#167448,color:#fff
```

## 4.1 From PD to physical memory

```mermaid
flowchart TD
    A["Selected PDE<br/>Physical address = 0x7558"]
    B["Extract PT Base Address<br/>0x8000"]

    A --> B

    C["PT Index<br/>5"]

    B --> D["MMU calculates PTE address"]
    C --> D

    D --> E["0x8000 + 5 × 8<br/>= 0x8028"]

    E --> F["Read 64-bit PTE at 0x8028"]

    F --> G["Stored Value<br/>0x80000000000F0007"]

    G --> H["Physical Frame Base<br/>0xF0000"]
    G --> I["Control Flags<br/>NX = 1<br/>RW = 1<br/>Present = 1"]

    J["Page Offset<br/>0x123"]

    H --> K["MMU calculates final address"]
    J --> K

    K --> L["0xF0000 + 0x123<br/>= 0xF0123"]

    L --> M["Read Actual Byte<br/>0xAA"]

    style A fill:#24558a,color:#fff
    style B fill:#7048a8,color:#fff
    style C fill:#24558a,color:#fff
    style E fill:#b36b16,color:#fff
    style F fill:#24558a,color:#fff
    style G fill:#7048a8,color:#fff
    style H fill:#167448,color:#fff
    style I fill:#a33c3c,color:#fff
    style J fill:#b36b16,color:#fff
    style L fill:#167448,color:#fff
    style M fill:#167448,color:#fff
```

### 4.1.1 Distinguish these five values

|Value|Meaning|
|---|---|
|`0x8000`|Physical base address of the PT|
|`0x8028`|Physical address of the selected PTE|
|`0x80000000000F0007`|64-bit value stored at `0x8028`|
|`0xF0000`|Physical frame base extracted from that value|
|`0xF0123`|Physical address of the requested byte|
|`0xAA`|Actual data stored at that address|

### 4.1.2 Visualize RAM itself

| Physical address | Stored content           | Purpose              |
| ---------------- | ------------------------ | -------------------- |
| `0x8000`         | 64-bit entry             | PTE[0]               |
| `0x8008`         | 64-bit entry             | PTE[1]               |
| `0x8010`         | 64-bit entry             | PTE[2]               |
| `0x8018`         | 64-bit entry             | PTE[3]               |
| `0x8020`         | 64-bit entry             | PTE[4]               |
| **`0x8028`**     | **`0x80000000000F0007`** | **PTE[5]**           |
| ...              | ...                      | ...                  |
| `0xF0000`        | Data byte                | Physical frame start |
| `0xF0001`        | Data byte                | Offset 1             |
| ...              | ...                      | ...                  |
| **`0xF0123`**    | **`0xAA`**               | **Requested byte**   |
| ...              | ...                      | ...                  |
| `0xF0FFF`        | Data byte                | Physical frame end   |

**Both `0x8028` and `0xF0123` are physical addresses.** The difference is what they locate.

- `0x8028` → Locates translation information.
- `0xF0123` → Locates actual program data.

The final PTE holds the physical frame base, and only after extracting that base does the MMU add the original 12-bit offset.

# 5. Inside the selected 64-bit PTE

The CPU reads the following value from physical address `0x8028`.

`0x80000000000F0007`

```mermaid
flowchart TD
    A["PTE · 64 bits<br/>0x80000000000F0007"]

    A --> B["Bit 63<br/>NX = 1"]
    A --> C["Physical Frame Address Field<br/>0xF0000"]
    A --> D["Bit 2<br/>U/S = 1"]
    A --> E["Bit 1<br/>R/W = 1"]
    A --> F["Bit 0<br/>Present = 1"]

    B --> G["Execution prohibited"]
    C --> H["Physical Data Frame"]
    D --> I["User accessible"]
    E --> J["Writable"]
    F --> K["Mapping present"]

    style A fill:#7048a8,color:#fff
    style B fill:#a33c3c,color:#fff
    style G fill:#a33c3c,color:#fff
    style C fill:#24558a,color:#fff
    style H fill:#167448,color:#fff
    style I fill:#167448,color:#fff
    style J fill:#167448,color:#fff
    style K fill:#167448,color:#fff
```

Other fields are omitted for simplicity.

# 6. How DEP determines execution permission

```mermaid
flowchart TD
    A["PML4E<br/>NX = 0"]
    B["PDPTE<br/>NX = 0"]
    C["PDE<br/>NX = 0"]
    D["PTE<br/>NX = 1"]

    A --> E
    B --> E
    C --> E
    D --> E

    E["Effective NX<br/>0 OR 0 OR 0 OR 1 = 1"]

    E --> F["Physical Frame<br/>0xF0000"]
    F --> G["Read byte AA<br/>Allowed"]
    F --> H["Write data<br/>Allowed"]
    F --> I["Execute instructions<br/>Blocked"]

    style A fill:#167448,color:#fff
    style B fill:#167448,color:#fff
    style C fill:#167448,color:#fff
    style D fill:#a33c3c,color:#fff
    style E fill:#a33c3c,color:#fff
    style G fill:#167448,color:#fff
    style H fill:#167448,color:#fff
    style I fill:#a33c3c,color:#fff
```

Read and write are permitted here because the other relevant permission flags allow them.

---

# 7. The entire concept in one diagram

```mermaid
flowchart TD
    A["Program requests a byte"]
    B["Virtual Address<br/>0x0000555555605123"]

    A --> B

    B --> C["VPN · 36 bits"]
    B --> D["Offset · 12 bits"]

    C --> E["Four 9-bit indices"]

    F["CR3<br/>Root physical address"]

    E --> G["MMU"]
    F --> G

    G --> H["Navigate four paging levels<br/>Read four 64-bit entries"]

    H --> I["Check permissions"]
    H --> J["Extract physical frame base"]

    J --> K["Frame base + offset"]
    D --> K

    K --> L["Physical Address<br/>0xF0123"]

    I -->|"Read permitted"| M["Read physical memory"]
    L --> M

    M --> N["Return byte 0xAA"]

    style B fill:#7048a8,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#b36b16,color:#fff
    style F fill:#7048a8,color:#fff
    style G fill:#24558a,color:#fff
    style I fill:#a33c3c,color:#fff
    style L fill:#167448,color:#fff
    style N fill:#167448,color:#fff
```

> [!summary] Remember forever
> 
> - **Virtual address** — Which logical byte?
> - **VPN** — Which virtual page?
> - **CR3** — Where does translation begin?
> - **9-bit index** — Which entry?
> - **64-bit entry** — Where to go next and what is permitted?
> - **Physical frame** — Where is the data stored?
> - **Offset** — Which exact byte?
> - **NX** — Can instructions be fetched from this page?
> - **MMU** — Who performs the translation?


# Virtual Memory and Paging - Active Recall

## 1. Virtual Memory Fundamentals

> [!question]- What is a virtual address space?
> A logical range of addresses available to a process.

> [!question]- How many bytes does one virtual address identify?
> One byte.

> [!question]- How large is a standard virtual page on x86-64?
> 4096 bytes (4 KiB or 0x1000).

> [!question]- Where is the actual data physically stored?
> Resident data is backed by physical memory (RAM) and may also be cached by the CPU.

> [!question]- Can two processes have the same virtual address?
> Yes. Their page tables can map it to different physical frames.

## 2. Virtual Address Structure

> [!question]- How is a 64-bit virtual address divided under four-level paging?
> 16-bit sign extension + 36-bit VPN + 12-bit offset.

> [!question]- How is the 36-bit VPN divided?
> Four 9-bit indices — PML4, PDPT, PD and PT.

> [!question]- Is a 9-bit index a physical address?
> No. It selects an entry within a table.

> [!question]- Why is each index exactly 9 bits?
> Each table contains 512 entries, and 2⁹ = 512.

> [!question]- Why is the page offset 12 bits?
> A 4 KiB page contains 4096 byte positions, and 2¹² = 4096.

> [!question]- Does the offset change during address translation?
> No. The original offset is preserved.

## 3. Page Tables and CR3

> [!question]- What is CR3?
> A CPU control register containing the physical base address of the root page table and additional control information.

> [!question]- Who loads CR3?
> The operating system kernel.

> [!question]- Why does CR3 contain a physical address?
> To begin translation without requiring another virtual address translation.

> [!question]- Where are page tables stored?
> In physical memory (RAM).

> [!question]- How large is each paging table?
> 4096 bytes.

> [!question]- How large is each paging entry?
> 64 bits (8 bytes).

> [!question]- How many entries does each table contain?
> 4096 ÷ 8 = 512 entries.

> [!question]- What does a higher-level entry contain?
> The physical base address of the next table and control flags, assuming a standard 4 KiB mapping.

> [!question]- What does the final PTE contain?
> The physical data frame base address and control flags.

> [!question]- Who performs address translation?
> The CPU's Memory Management Unit (MMU).

## 4. Address Translation Calculations

> [!question]- How is the physical address of an entry calculated?
> Entry Address = Table Base + (Index × 8)

> [!question]- If PT base = 0x8000 and PT index = 5, what is the PTE address?
> 0x8000 + (5 × 8)
> = 0x8000 + 0x28
> = 0x8028

> [!question]- Does 0x8028 contain the requested program byte?
> No. It contains the 64-bit PTE describing the mapping.

> [!question]- What is the difference between the PTE address and the physical frame base?
> The PTE address locates the entry itself. The physical frame base is extracted from the entry's contents.

> [!question]- How is the final physical address calculated?
> Physical Address = Physical Frame Base + Page Offset

> [!question]- If frame base = 0xF0000 and offset = 0x123, what is the final physical address?
> 0xF0000 + 0x123 = 0xF0123

> [!question]- If 0xF0123 contains 0xAA, what does a single-byte read return?
> 0xAA.

## 5. NX and DEP

> [!question]- What does NX stand for?
> No Execute.

> [!question]- Which bit represents NX?
> Bit 63 of a paging entry when NX is enabled.

> [!question]- Does the virtual address itself contain the NX bit?
> No. NX is stored in paging entries.

> [!question]- How many NX bits participate in a four-level 4 KiB page walk?
> Four — one from each selected paging entry.

> [!question]- What happens if any selected NX bit is 1?
> Instruction execution from that page is prohibited.

> [!question]- What is the effective NX if the four NX bits are 0, 0, 1, 0?
> 0 OR 0 OR 1 OR 0 = 1.
> Execution is prohibited.

> [!question]- Does NX prevent reading or writing?
> No. Other permission flags control those operations.

> [!question]- Does NX apply to an individual byte or the entire page?
> The entire page. Higher-level NX restrictions can cover multiple pages.

## 6. TLB and Performance

> [!question]- What does TLB stand for?
> Translation Lookaside Buffer.

> [!question]- What does the TLB cache?
> Virtual-to-physical page translations and associated permissions.

> [!question]- Does the TLB store actual program data such as 0xAA?
> No. CPU data caches handle actual program data.

> [!question]- What happens during a TLB hit?
> The CPU reuses a cached translation and avoids the page table walk.

> [!question]- What happens during a TLB miss?
> The CPU performs a page table walk unless other translation caches supply intermediate information.

> [!question]- How many memory accesses are required for a complete uncached four-level translation and one data read?
> Four paging-entry reads + one data read = five memory accesses.

> [!question]- Can one cached page translation serve all 4096 bytes of a page?
> Yes. The CPU reuses the frame base with different offsets.

## 7. Final Concept Check

> [!question]- Explain the entire translation process in one sentence.
> CR3 provides the root table base, the MMU uses four VPN indices to locate successive paging entries, checks permissions, extracts the physical frame base and adds the original offset to locate the requested byte.

> [!question]- What is the responsibility of each component?
> - CR3 → Where to start.
> - VPN → Which virtual page.
> - Index → Which entry.
> - Entry → Where to go next.
> - Flags → What is permitted.
> - Frame → Where the data resides.
> - Offset → Which exact byte.
> - MMU → Performs translation.
> - TLB → Caches translations.
> - NX → Restricts instruction execution.
