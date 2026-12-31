
**Topics covered**

- Control Register 3 (CR3)
- Root page table physical address
- Kernel management of CR3
- Paging table structure
- 9-bit paging indices
- 64-bit paging entries
- Table base addresses
- Entry address calculation
- Four-level page table traversal
    - PML4
    - PDPT
    - Page Directory
    - Page Table
- Physical frame identification
- Final physical address calculation
- Interactive Mermaid example
- Active recall questions

**Learning objective:** Understand how the CPU locates paging structures and navigates them to translate virtual addresses.

# CR3 and Page Table Walk

**CR3** is a 64-bit CPU register that holds the physical base address of the root page table (PML4), alongside control information. The OS kernel loads this address into CR3.

Each 9-bit VPN index selects one of 512 entries within a table. Each entry occupies 8 bytes and contains address information and permission flags.

$\[ \boxed{\text{Entry address}=\text{Base}+(\text{Index}\times8)} \]$

## Interactive example

```mermaid
flowchart TD
    A["CR3 = 0x1000"]
    B["PML4 — Index 5<br/>0x1000 + 5 × 8"]
    C["PDPT — Index 3<br/>0x5000 + 3 × 8"]
    D["PD — Index 7<br/>0x9000 + 7 × 8"]
    E["PT — Index 2<br/>0xB000 + 2 × 8"]
    F["Physical Frame<br/>0xF000"]
    G["Actual Byte<br/>0xF123"]

    A --> B
    B -->|"0x5000"| C
    C -->|"0x9000"| D
    D -->|"0xB000"| E
    E -->|"0xF000"| F
    F -->|"+ Offset 0x123"| G

    style A fill:#7048a8,color:#fff
    style B fill:#24558a,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#24558a,color:#fff
    style E fill:#24558a,color:#fff
    style F fill:#176b46,color:#fff
    style G fill:#b36b16,color:#fff
```

## Test yourself

> [!question]- Who provides the PML4 base address?  
> CR3, configured by the OS kernel.

> [!question]- Is a 9-bit index a physical address?  
> No. It is a numerical position between 0 and 511.

> [!question]- If the table base is 0x1000 and the index is 5, where is the entry?  
> `0x1000 + (5 × 8) = 0x1028`

> [!question]- Where are all four tables stored?  
> In physical memory (RAM).

> [!question]- What happens if any selected entry has NX = 1?  
> The corresponding page is non-executable, assuming NX is enabled.

> [!summary] Remember  
> **CR3** → Where to start.  
> **Index** → Which entry to select.  
> **Entry** → Where to go next and what is permitted.  
> **Offset** → Which exact byte to access.
