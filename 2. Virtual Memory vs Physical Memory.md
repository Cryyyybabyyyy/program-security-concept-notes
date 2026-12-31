
**Topics covered**

- Virtual memory abstraction
- Physical memory and RAM
- Virtual and physical address distinction
- Virtual pages and physical frames
- Virtual-to-physical memory mapping
- Page mapping using the book analogy
- Byte-level address translation
- Page base addresses
- Page offsets
- Offset preservation during translation
- Purpose of 4 KiB pages
- Memory mapping efficiency
- Virtual memory reservation and physical allocation

**Learning objective:** Understand how logical memory addresses correspond to physical storage.

---

Basically just like and ebook and physical book , physical book has words and each words had it's address but the ebook only contains correspondent address of that word but doesnt hold read address. when someone reads the ebook , something translates that specific word form the real book.

|Book analogy|Computer memory|
|---|---|
|Virtual book|Virtual address space|
|Virtual book page|Virtual page|
|Physical book|Physical memory (RAM)|
|Physical book page|Physical frame|
|Character position within a page|Page offset|
|Book mapping directory|Page tables|
|Translator|MMU|
|Actual characters|Actual data|
Suppose reader want to read character number 50 on virtual page 3.

```mermaid
flowchart TD
    A["Virtual Book<br/>Page 3, Character 50"]
    B["Translator — MMU"]
    C["Mapping Directory<br/>Virtual Page 3 → Physical Page 87"]
    D["Physical Book<br/>Page 87, Character 50"]
    E["Actual Character — A"]

    A --> B
    C --> B
    B --> D
    D --> E

    style A fill:#7048a8,color:#fff
    style B fill:#24558a,color:#fff
    style C fill:#b36b16,color:#fff
    style D fill:#176b46,color:#fff
    style E fill:#176b46,color:#fff
```
## 1. Virtual memory vs physical memory

A virtual page represents a **range of 4096 virtual byte addresses**. A physical frame provides 4096 bytes of actual memory storage.

```mermaid 
flowchart LR
    subgraph V["Virtual Page — 4096 bytes"]
        A["0x400000"]
        B["0x400001"]
        C["0x400002"]
        D["..."]
        E["0x400FFF"]
    end

    subgraph P["Physical Frame — 4096 bytes"]
        F["0x800000 → 41"]
        G["0x800001 → 42"]
        H["0x800002 → 43"]
        I["..."]
        J["0x800FFF → FF"]
    end

    A --> F
    B --> G
    C --> H
    D --> I
    E --> J

    style V fill:#24558a,color:#fff
    style P fill:#176b46,color:#fff
```

Both sides represent access to the **same underlying data**. There are no two separate copies.

## 2. What does a virtual address indicate?

Suppose your program accesses:

`0x400002`

|Component|Value|
|---|---|
|Virtual page base|`0x400000`|
|Offset|`0x002`|
|Mapped physical frame base|`0x800000`|
|Physical address|`0x800002`|
|Actual data|`0x43`|

The program sees `0x400002`, while the hardware translates it to `0x800002`.

## 3. Why is a virtual page 4096 bytes?

Because the CPU maps memory in groups of 4096 bytes when using standard 4 KiB pages.

Instead of maintaining 4096 individual address translations, it maintains one page mapping.

|Virtual page|Physical frame|
|---|---|
|`0x400000–0x400FFF`|`0x800000–0x800FFF`|

The offset remains unchanged.

This means **one mapping handles 4096 individual byte addresses.**

## 4. The most important distinction

|Concept|Meaning|
|---|---|
|Virtual address|Logical location of one byte|
|Virtual page|Group of 4096 logical byte addresses|
|Page table entry|Mapping information and permissions|
|Physical frame|4096 bytes of physical memory|
|Physical address|Physical location of one byte|

A virtual page can even exist as a reserved range without currently having a physical frame allocated to it.

**The size of a virtual page describes how much memory it represents, not how much physical storage the virtual page itself consumes.**

