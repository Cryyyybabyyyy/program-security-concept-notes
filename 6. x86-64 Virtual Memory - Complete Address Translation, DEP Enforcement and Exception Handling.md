## **Topics covered**

- End-to-end virtual-to-physical address translation
- End-to-end DEP enforcement
- Hardware and operating system interaction
- Integrated memory protection architecture
- Complete execution flow visualisation

#### Nine-stage architecture diagram

|Stage|Topic|
|--:|---|
|01|Operating system initialisation|
|02|CPU memory access request|
|03|Virtual address decomposition|
|04|CPU memory management unit and TLB|
|05|Physical RAM and four-level page table walk|
|06|Address translation and permission extraction|
|07|Memory access and DEP enforcement|
|08|CPU hardware exception handling|
|09|Linux kernel exception handling|

**Learning objective:** Connect all previously studied mechanisms into a single end-to-end architectural model.
# 1. Virtual-to-Physical Address Translation

- Virtual address decomposition
- VPN and page offset
- Four 9-bit indices
- CR3 and root page table
- MMU and four-level page table walk
- 64-bit paging entries
- Physical frame extraction
- Physical address calculation
- Actual data retrieval
- TLB caching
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


# 2. DEP Enforcement and Exception Handling 

- EFER.NXE activation
- NX permissions across all four levels
- Instruction fetch permission checks
- TLB permission enforcement
- Page fault generation
- CR2 and page-fault error code
- IDT and kernel exception handling
- SIGSEGV and process termination

```mermaid
flowchart TD
    A["Operating System Kernel"]

    A --> B["Enable EFER.NXE = 1"]
    A --> C["Configure paging entries<br/>NX = 1"]

    B --> D["NX Protection Active"]
    C --> D

    D --> E["CPU requests instruction fetch"]

    E --> F{"TLB Hit?"}

    F -->|"Yes"| G["Cached permissions"]
    F -->|"No"| H["Page Table Walk"]

    G --> I{"Execution permitted?"}
    H --> I

    I -->|"Yes"| J["Normal execution"]

    I -->|"No"| K["NX Violation"]

    subgraph HARDWARE["CPU Hardware"]
        K --> L["Raise Page Fault · #PF"]
        L --> M["CR2 = Faulting Address"]
        M --> N["Provide Error Code"]
        N --> O["Exception Vector 14"]
    end

    subgraph OS["Linux Kernel"]
        O --> P["Page Fault Handler"]
        P --> Q["Confirm protection violation"]
        Q --> R["Deliver SIGSEGV"]
    end

    R --> S["Default process termination"]

    style B fill:#7048a8,color:#fff
    style C fill:#7048a8,color:#fff
    style F fill:#b36b16,color:#fff
    style I fill:#b36b16,color:#fff
    style J fill:#167448,color:#fff
    style K fill:#a33c3c,color:#fff
    style L fill:#a33c3c,color:#fff
    style P fill:#24558a,color:#fff
    style R fill:#a33c3c,color:#fff
    style S fill:#a33c3c,color:#fff
```


# x86-64 Virtual Memory : Complete Address Translation, DEP Enforcement and Exception Handling

```mermaid
flowchart TD

    subgraph INIT["1. Operating System Initialisation"]
        OS["Operating System Kernel"]
        NXE["Enable EFER.NXE = 1"]
        CONFIG["Configure Paging Entries<br/>NX = 1 for protected data pages"]
        DEP["NX Protection Active"]

        OS --> NXE
        OS --> CONFIG
        NXE --> DEP
        CONFIG --> DEP
    end

    subgraph REQUEST["2. CPU Memory Access Request"]
        A["Program requests a byte"]
        RIP["RIP identifies instruction address"]
        FETCH["CPU requests instruction fetch"]
        B["Virtual Address<br/>0x0000555555605123"]

        A --> B
        RIP --> FETCH --> B
    end

    DEP --> RIP
    DEP --> A

    subgraph VA["3. Virtual Address Decomposition"]
        SIGN["Sign Extension<br/>16 bits · 0x0000"]
        C["VPN · 36 bits"]
        D["Offset · 12 bits<br/>0x123"]
        E["Four 9-bit indices"]

        IDX1["PML4 Index<br/>170"]
        IDX2["PDPT Index<br/>341"]
        IDX3["PD Index<br/>171"]
        IDX4["PT Index<br/>5"]

        B --> SIGN
        B --> C
        B --> D

        C --> E

        E --> IDX1
        E --> IDX2
        E --> IDX3
        E --> IDX4
    end

    subgraph CPU["4. CPU · Memory Management Unit"]
        G["MMU"]
        TLB{"TLB Hit?"}
        CACHE["Retrieve Cached Translation<br/>and Permissions"]
        F["CR3<br/>Root Physical Base = 0x1000"]
        H["Navigate Four Paging Levels<br/>Read Four 64-bit Entries"]

        G --> TLB
        TLB -->|"Yes"| CACHE
        TLB -->|"No"| F
        F --> H
    end

    E --> G

    subgraph RAM["5. Physical RAM · Four-Level Page Table Walk"]

        PML4["PML4 · 4096 bytes<br/>Base = 0x1000"]

        PML4E["① PML4E Address<br/>0x1000 + 170 × 8<br/>= 0x1550"]

        PML4V["Read 64-bit Entry<br/>Value = 0x6007<br/>NX = 0"]

        PDPT["PDPT · 4096 bytes<br/>Base = 0x6000"]

        PDPTE["② PDPTE Address<br/>0x6000 + 341 × 8<br/>= 0x6AA8"]

        PDPTV["Read 64-bit Entry<br/>Value = 0x7007<br/>NX = 0"]

        PD["PD · 4096 bytes<br/>Base = 0x7000"]

        PDE["③ PDE Address<br/>0x7000 + 171 × 8<br/>= 0x7558"]

        PDV["Read 64-bit Entry<br/>Value = 0x8007<br/>NX = 0"]

        PT["PT · 4096 bytes<br/>Base = 0x8000"]

        PTE["④ PTE Address<br/>0x8000 + 5 × 8<br/>= 0x8028"]

        PTEV["Read 64-bit Entry<br/>Value = 0x80000000000F0007<br/>NX = 1"]

        PML4 --> PML4E --> PML4V
        PML4V -->|"Extract Base 0x6000"| PDPT

        PDPT --> PDPTE --> PDPTV
        PDPTV -->|"Extract Base 0x7000"| PD

        PD --> PDE --> PDV
        PDV -->|"Extract Base 0x8000"| PT

        PT --> PTE --> PTEV
    end

    H --> PML4

    IDX1 -.->|"Select Entry"| PML4E
    IDX2 -.->|"Select Entry"| PDPTE
    IDX3 -.->|"Select Entry"| PDE
    IDX4 -.->|"Select Entry"| PTE

    subgraph TRANS["6. Address Translation and Permission Extraction"]

        J["Extract Physical Frame Base<br/>0xF0000"]

        NX["Calculate Effective NX<br/>0 OR 0 OR 0 OR 1 = 1"]

        PERM["Effective Permissions<br/>Read = 1<br/>Write = 1<br/>Execute = 0"]

        STORE["Cache Translation<br/>and Permissions in TLB"]

        I["Check Permissions"]

        K["Frame Base + Offset<br/>0xF0000 + 0x123"]

        L["Physical Address<br/>0xF0123"]

        PTEV --> J

        PML4V -.-> NX
        PDPTV -.-> NX
        PDV -.-> NX
        PTEV -.-> NX

        NX --> PERM

        J --> STORE
        PERM --> STORE

        PERM --> I

        J --> K
        D --> K
        K --> L

        CACHE --> I
        CACHE -->|"Cached Frame Base"| K
    end

    subgraph ACCESS["7. Memory Access and DEP Enforcement"]

        TYPE{"Type of Memory Access?"}

        READ["Data Read"]
        WRITE["Data Write"]
        EXEC["Instruction Fetch"]

        RCHK{"Read Permitted?"}
        WCHK{"Write Permitted?"}
        XCHK{"Execution Permitted?"}

        M["⑤ Read Physical Memory"]
        N["Return Byte 0xAA to CPU"]

        WM["Write Data to Physical Memory"]

        SUCCESS["Instruction Fetch Succeeds"]
        DECODE["Decode and Execute"]
        NORMAL["Normal Execution"]

        VIOLATION["NX Violation"]

        I --> TYPE

        TYPE --> READ
        TYPE --> WRITE
        TYPE --> EXEC

        READ --> RCHK
        WRITE --> WCHK
        EXEC --> XCHK

        RCHK -->|"Yes"| M
        L --> M
        M --> N

        WCHK -->|"Yes"| WM
        L --> WM

        XCHK -->|"Yes · NX = 0"| SUCCESS
        SUCCESS --> DECODE --> NORMAL

        XCHK -->|"No · NX = 1"| VIOLATION
    end

    subgraph HARDWARE["8. CPU Hardware Exception Handling"]

        PF["CPU Raises Page Fault<br/>#PF"]

        CR2["CR2 Stores Faulting Virtual Address<br/>0x0000555555605123"]

        ERROR["Provide Page Fault Error Code"]

        BITS["User-mode NX Violation<br/>I/D = 1<br/>RSVD = 0<br/>U/S = 1<br/>W/R = 0<br/>P = 1"]

        HEX["Error Code<br/>10101 binary = 0x15"]

        VECTOR["Exception Vector 14<br/>0x0E"]

        IDT["Interrupt Descriptor Table<br/>Entry 14"]

        SAVE["Save Execution Context"]

        SWITCH["Transfer Control<br/>Ring 3 to Ring 0"]

        VIOLATION --> PF
        PF --> CR2
        CR2 --> ERROR
        ERROR --> BITS
        BITS --> HEX
        HEX --> VECTOR
        VECTOR --> IDT
        IDT --> SAVE
        SAVE --> SWITCH
    end

    subgraph KERNEL["9. Linux Kernel Exception Handling"]

        HANDLER["Linux Page Fault Handler"]

        INSPECT["Inspect Faulting Address<br/>and Error Code"]

        RESOLVE{"Can the Fault Be Resolved?"}

        FIX["Resolve Mapping<br/>or Permission Issue"]

        RESUME["Resume Execution"]

        CONFIRM["Confirm Unresolved<br/>Protection Violation"]

        SIGNAL["Deliver SIGSEGV<br/>Signal 11"]

        ACCERR["SEGV_ACCERR<br/>Invalid Permissions on Mapped Memory"]

        HANDLE{"Signal Handled?"}

        USERHANDLER["User Signal Handler"]

        TERMINATE["Default Process Termination"]

        CORE["Possible Core Dump"]

        SWITCH --> HANDLER
        HANDLER --> INSPECT
        INSPECT --> RESOLVE

        RESOLVE -->|"Yes"| FIX
        FIX --> RESUME

        RESOLVE -->|"No"| CONFIRM
        CONFIRM --> SIGNAL
        SIGNAL --> ACCERR
        ACCERR --> HANDLE

        HANDLE -->|"Yes"| USERHANDLER
        HANDLE -->|"No"| TERMINATE
        TERMINATE --> CORE
    end

    style OS fill:#b36b16,color:#fff
    style NXE fill:#7048a8,color:#fff
    style CONFIG fill:#7048a8,color:#fff
    style DEP fill:#7048a8,color:#fff

    style A fill:#24558a,color:#fff
    style RIP fill:#7048a8,color:#fff
    style FETCH fill:#24558a,color:#fff
    style B fill:#7048a8,color:#fff

    style SIGN fill:#555,color:#fff
    style C fill:#24558a,color:#fff
    style D fill:#b36b16,color:#fff
    style E fill:#24558a,color:#fff

    style IDX1 fill:#24558a,color:#fff
    style IDX2 fill:#24558a,color:#fff
    style IDX3 fill:#24558a,color:#fff
    style IDX4 fill:#24558a,color:#fff

    style G fill:#24558a,color:#fff
    style F fill:#7048a8,color:#fff
    style TLB fill:#b36b16,color:#fff
    style CACHE fill:#167448,color:#fff
    style STORE fill:#167448,color:#fff

    style PML4E fill:#24558a,color:#fff
    style PDPTE fill:#24558a,color:#fff
    style PDE fill:#24558a,color:#fff
    style PTE fill:#24558a,color:#fff

    style PML4V fill:#167448,color:#fff
    style PDPTV fill:#167448,color:#fff
    style PDV fill:#167448,color:#fff
    style PTEV fill:#a33c3c,color:#fff

    style J fill:#167448,color:#fff
    style NX fill:#a33c3c,color:#fff
    style PERM fill:#b36b16,color:#fff
    style I fill:#b36b16,color:#fff
    style K fill:#167448,color:#fff
    style L fill:#167448,color:#fff

    style TYPE fill:#b36b16,color:#fff
    style RCHK fill:#b36b16,color:#fff
    style WCHK fill:#b36b16,color:#fff
    style XCHK fill:#b36b16,color:#fff

    style M fill:#167448,color:#fff
    style N fill:#167448,color:#fff
    style WM fill:#167448,color:#fff
    style SUCCESS fill:#167448,color:#fff
    style DECODE fill:#167448,color:#fff
    style NORMAL fill:#167448,color:#fff

    style VIOLATION fill:#a33c3c,color:#fff
    style PF fill:#a33c3c,color:#fff
    style CR2 fill:#7048a8,color:#fff
    style ERROR fill:#a33c3c,color:#fff
    style BITS fill:#a33c3c,color:#fff
    style HEX fill:#a33c3c,color:#fff
    style VECTOR fill:#a33c3c,color:#fff

    style IDT fill:#24558a,color:#fff
    style SAVE fill:#24558a,color:#fff
    style SWITCH fill:#24558a,color:#fff
    style HANDLER fill:#24558a,color:#fff
    style INSPECT fill:#24558a,color:#fff

    style RESOLVE fill:#b36b16,color:#fff
    style FIX fill:#167448,color:#fff
    style RESUME fill:#167448,color:#fff

    style CONFIRM fill:#a33c3c,color:#fff
    style SIGNAL fill:#a33c3c,color:#fff
    style ACCERR fill:#a33c3c,color:#fff
    style HANDLE fill:#b36b16,color:#fff
    style USERHANDLER fill:#24558a,color:#fff
    style TERMINATE fill:#a33c3c,color:#fff
    style CORE fill:#a33c3c,color:#fff
```

### Colour legend

|Colour|Meaning|
|---|---|
|🟣 Purple|CPU registers and configuration|
|🔵 Blue|Address translation and kernel operations|
|🟠 Orange|Decisions, offsets and permission checks|
|🟢 Green|Successful operations and valid translations|
|🔴 Red|Protection restrictions, violations and exceptions|