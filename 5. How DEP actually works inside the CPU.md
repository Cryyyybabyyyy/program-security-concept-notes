
## **Topics covered**
#### Hardware configuration

- Data Execution Prevention (DEP)
- No-Execute (NX)
- No-Execute Enable (NXE)
- Model-Specific Registers (MSRs)
- IA32_EFER register
- EFER.NXE and paging-entry NX distinction
- Operating system configuration of execution permissions

#### CPU execution internals

- Instruction pointer (RIP)
- CPU instruction cycle
- Instruction fetching
- Instruction decoding
- Instruction execution
- Data read operations
- Data write operations
- Memory access classification
- Hardware permission enforcement

#### Translation caching

- Translation Lookaside Buffer (TLB)
- Instruction TLB (iTLB)
- Data TLB (dTLB)
- Translation caching
- Permission caching
- TLB hits and misses
- Instruction and data caches

#### Hardware exception handling

- NX protection violations
- Page fault exception (`#PF`)
- Non-present page faults
- Protection violations
- Control Register 2 (CR2)
- CR2 vs CR3
- Page-fault error-code structure
- User-mode execution protection faults
- Error-code calculation (`0x15`)
- Interrupt Descriptor Table (IDT)
- Exception vectors
- CPU execution-context preservation
- Ring 3 to Ring 0 transition

#### Linux kernel response

- Linux page fault handler
- Recoverable and unrecoverable faults
- Signal generation and delivery
- `SIGSEGV`
- `SEGV_ACCERR`
- Process termination
- Core dumps

**Learning objective:** Understand how hardware detects execution permission violations and how the operating system responds.

---


**Scenario :**

| Property         | Value                |
| ---------------- | -------------------- |
| Virtual address  | `0x0000555555605123` |
| Physical address | `0xF0123`            |
| Stored byte      | `0xAA`               |
| Region           | Heap                 |
| Permissions      | `RW-`                |
| Effective NX     | `1`                  |
## 1.Who enables NX?


> bit 63 of a paging entry represents NX.

==🔴But how does the CPU know whether it should interpret bit 63 as an execution restriction?

- There is another register responsible for enabling this functionality.
### 1.1 IA32_EFER
**Extended Feature Enable Register (EFER)** is a 64-bit Model-Specific Register (MSR) inside the CPU.

An MSR is a special register used to configure processor features.

| Property       | Value             |
| -------------- | ----------------- |
| Register       | IA32_EFER         |
| Size           | 64 bits           |
| MSR identifier | `0xC0000080`      |
| Relevant bit   | 11                |
| Bit name       | NXE               |
| Full meaning   | No-Execute Enable |

The MSR identifier is a special register number, separate from virtual and physical memory addresses.

### 1.2 NXE vs NX

Imagine a building with a central security system and individual door restrictions.

- **NXE** enables the security system.
- **NX** determines which doors prohibit execution.
```mermaid
flowchart TD
    A["Operating System Kernel"]

    subgraph CPU["CPU"]
        B["IA32_EFER Register"]
        C["Bit 11 · NXE = 1"]
    end

    subgraph RAM["Physical RAM"]
        D["Code Page Entry<br/>NX = 0"]
        E["Heap Page Entry<br/>NX = 1"]
        F["Stack Page Entry<br/>NX = 1"]
    end

    A --> B
    B --> C

    A --> D
    A --> E
    A --> F

    C --> G["CPU enforces NX permissions"]

    D --> G
    E --> G
    F --> G

    style C fill:#24558a,color:#fff
    style D fill:#167448,color:#fff
    style E fill:#a33c3c,color:#fff
    style F fill:#a33c3c,color:#fff
```

The kernel enables NX functionality on supporting processors and manages individual page permissions.

| EFER.NXE | Paging entry NX | Meaning                                    |
| -------: | --------------: | ------------------------------------------ |
|        0 |               0 | NX protection disabled                     |
|        0 |               1 | Reserved-bit violation for a present entry |
|        1 |               0 | This entry permits execution under NX      |
|        1 |               1 | Execution prohibited                       |

Remember that higher-level entries can also restrict execution.

> [!important]  
> **NXE lives inside the CPU.**
> 
> **NX lives inside paging entries stored in RAM.**


## 2. What happens inside the CPU?

Before understanding DEP violations, we need to understand how the CPU accesses memory.

### 2.1 Three types of memory access

The CPU distinguishes between three fundamental operations.

| Operation         | Meaning                       | Required permission |
| ----------------- | ----------------------------- | ------------------- |
| Data read         | Retrieve data                 | R                   |
| Data write        | Store data                    | W                   |
| Instruction fetch | Retrieve machine instructions | X                   |

Suppose our heap page contains the byte `0xAA`.

```mermaid
flowchart TD
    A["Virtual Address<br/>0x0000555555605123"]
    B["Mapped Physical Address<br/>0xF0123"]
    C["Stored Byte<br/>0xAA"]

    A --> B --> C

    C --> D["Data Read"]
    C --> E["Data Write"]
    C --> F["Instruction Fetch"]

    D --> G["Allowed"]
    E --> H["Allowed"]
    F --> I["Prohibited"]

    style C fill:#7048a8,color:#fff
    style G fill:#167448,color:#fff
    style H fill:#167448,color:#fff
    style I fill:#a33c3c,color:#fff
```

The same address can produce different outcomes depending on the requested operation.

### 2.2 How does the CPU distinguish them?

Consider these assembly instructions.

#### Data read

```
mov rax, [rsp]
```

The CPU understands that it needs to retrieve eight bytes of data from the memory location identified by `RSP`.

#### Data write

```
mov [rsp], rax
```

The CPU understands that it needs to store eight bytes of data at that location.

#### Instruction fetch

During ordinary execution, the instruction-fetch hardware uses the instruction address associated with `RIP` to retrieve machine instructions.
```mermaid
flowchart TD
    A["RIP<br/>Instruction Address"]
    B["Fetch instruction"]
    C["Decode instruction"]
    D["Execute instruction"]
    E["Determine next instruction address"]

    A --> B --> C --> D --> E
    E --> A

    style A fill:#7048a8,color:#fff
    style B fill:#24558a,color:#fff
    style D fill:#167448,color:#fff
```

This is a simplified CPU instruction cycle. Modern processors have considerably more complex pipelines.

==🟢**DEP protection is relevant during jthe instruction-fetch stage.**

==🟢The processor checks whether it is permitted to fetch instructions from the requested page. It does not need to examine the contents to decide whether execution is authorised.==


## 3. What is the TLB doing here?


```mermaid
flowchart TD
    A["RIP provides instruction address"]
    B["CPU requests instruction fetch"]
    C["MMU checks address translation"]
    D{"Translation cached in TLB?"}
    E["Use cached translation and permissions"]
    F["Hardware walks page tables"]
    G{"Execution permitted?"}
    H["Instruction fetch succeeds"]
    I["Decode and execute"]
    J["Page fault #PF"]
    K["Kernel exception handler"]

    A --> B --> C --> D
    D -->|Yes| E --> G
    D -->|No| F --> G
    G -->|Yes| H --> I
    G -->|No| J --> K

    style G fill:#a06b16,color:#fff
    style H fill:#176b46,color:#fff
    style I fill:#176b46,color:#fff
    style J fill:#9c3030,color:#fff
    style K fill:#843939,color:#fff
```


**Obtaining `0xAA` from physical storage could require five memory accesses:** 
1. Read PML4E.
2. Read PDPTE.
3. Read PDE.
4. Read PTE.
5. Read actual data.
Repeating this entire process for every instruction would be expensive.

### 3.1 Translation Lookaside Buffer

The TLB is a specialized cache inside the CPU that stores recently used address translations and relevant permissions.
```mermaid
flowchart TD
    subgraph CPU["CPU"]
        A["RIP"]
        B["Instruction Fetch Unit"]
        C["MMU"]
        D["Instruction TLB"]
        E["Data TLB"]
        F["CR3"]
    end

    subgraph RAM["Physical RAM"]
        G["Page Tables"]
        H["Physical Data Frames"]
    end

    A --> B --> C
    C --> D
    C --> E
    F --> G
    C -->|"Translation miss"| G
    G -->|"Cache translation"| D
    G -->|"Cache translation"| E
    C -->|"Permitted access"| H

    style D fill:#b36b16,color:#fff
    style E fill:#b36b16,color:#fff
    style F fill:#7048a8,color:#fff
    style G fill:#24558a,color:#fff
    style H fill:#167448,color:#fff
```
Modern CPUs commonly have separate instruction and data TLBs, alongside additional shared translation caches.

| Cache             | Responsibility                   |
| ----------------- | -------------------------------- |
| iTLB              | Instruction address translations |
| dTLB              | Data address translations        |
| Instruction cache | Actual machine instruction bytes |
| Data cache        | Actual program data              |

### 3.2 What does a TLB entry contain?

A simplified conceptual TLB looks like this.

|Virtual page base|Physical frame base|Write|Execute|
|---|---|--:|--:|
|`0x401000`|`0xE3000`|0|1|
|`0x555555605000`|`0xF0000`|1|0|
|`0x7FFFFFFFC000`|`0x98000`|1|0|

Suppose the CPU accesses our example virtual address again.

```
0x0000555555605123
```

If a suitable translation is cached, the CPU can immediately obtain:

- Physical frame base = `0xF0000`
- Offset = `0x123`
- Writable = Yes
- Executable = No

 $0xF0000+0x123=0xF0123$ 

It can skip the full page table walk.

**A TLB hit does not bypass permission checking.** The cached permissions are still enforced.

## 4. What happens when DEP is violated?

**MOST IMPORTANT TOPIC** 

Suppose the CPU requires an instruction fetch from our example heap page.

The effective permissions are `RW-`.
```mermaid
flowchart TD
    A["RIP identifies instruction address"]
    B["CPU requests instruction fetch"]
    C{"Translation cached?"}

    D["Retrieve cached translation<br/>and permissions"]
    E["Perform page table walk"]

    F{"Effective NX = 1?"}

    G["Instruction fetch permitted"]
    H["Decode and execute"]

    I["Instruction fetch prohibited"]
    J["CPU raises #PF"]
    K["Transfer control to kernel"]

    A --> B --> C
    C -->|"Yes"| D
    C -->|"No"| E
    D --> F
    E --> F

    F -->|"No"| G --> H
    F -->|"Yes"| I --> J --> K

    style F fill:#b36b16,color:#fff
    style G fill:#167448,color:#fff
    style H fill:#167448,color:#fff
    style I fill:#a33c3c,color:#fff
    style J fill:#a33c3c,color:#fff
    style K fill:#24558a,color:#fff
```
Assuming all other permissions are satisfied, an NX violation produces a **page fault exception**.

### 4.1 What is a page fault?

A page fault is a CPU-generated exception indicating that a requested memory access cannot be completed under the current paging conditions.

There are two common categories.

|Category|Example|
|---|---|
|Non-present page|Required mapping is currently absent|
|Protection violation|Mapping exists, but the requested operation is prohibited|

- A DEP violation belongs to the second category.
- The page exists. The data exists. The translation may even be cached.
- **The requested execution permission is missing.**
### 4.2 What information does the CPU provide?

When the page fault occurs, the CPU provides information that allows the kernel to investigate its cause.

| Component   | Responsibility                                 |
| ----------- | ---------------------------------------------- |
| `#PF`       | Page fault exception                           |
| Vector 14   | Identifies the exception type                  |
| `CR2`       | Contains the faulting linear address           |
| Error code  | Describes the reason for the fault             |
| Saved `RIP` | Identifies the interrupted instruction context |

#### CR2 vs CR3

|Register|Purpose|
|---|---|
|CR2|Where did the page fault occur?|
|CR3|Where does page table translation begin?|
|EFER|Which extended CPU features are enabled?|

For our example:

|Register|Value|
|---|---|
|CR3 root base|`0x1000`|
|CR2 after the fault|`0x0000555555605123`|

Notice that CR2 contains the **faulting virtual address**, rather than the translated physical address `0xF0123`.

### 4.3 Page-fault error code

The CPU also supplies an error code containing individual bits describing the fault

| Bit | Name | 0                         | 1                      |
| --: | ---- | ------------------------- | ---------------------- |
|   0 | P    | Non-present               | Protection violation   |
|   1 | W/R  | Read-type access          | Write                  |
|   2 | U/S  | Supervisor                | User                   |
|   3 | RSVD | No reserved-bit violation | Reserved-bit violation |
|   4 | I/D  | Data access               | Instruction fetch      |
These are the relevant low-order bits. Additional architecture-specific fields exist.

#### Example : user-mode NX violation

Consider an ordinary user-mode instruction-fetch protection violation with no additional error conditions.

|Bit|Name|Value|Reason|
|--:|---|--:|---|
|4|I/D|1|Instruction fetch|
|3|RSVD|0|No reserved-bit violation|
|2|U/S|1|User-mode process|
|1|W/R|0|No write operation|
|0|P|1|Protection violation|

Therefore:

                             $10101_2=21_{10}=0x15$ 

The CPU can supply the following information.

```
Exception  = #PF
Vector     = 14
CR2        = 0x0000555555605123
Error code = 0x15
```

The kernel can determine that a user-mode instruction fetch encountered a protection violation.

## 5. How does the CPU contact the kernel?

==🟢This introduces another important structure called the **Interrupt Descriptor Table (IDT)**.

In the conventional x86-64 exception-handling mechanism, **the IDT contains entries describing how the CPU should transfer control to exception handlers.**

|Vector|Exception|Meaning|
|--:|---|---|
|0|`#DE`|Divide error|
|3|`#BP`|Breakpoint|
|6|`#UD`|Invalid opcode|
|13|`#GP`|General protection fault|
|14|`#PF`|Page fault|

==🔴When an NX violation occurs, the processor uses exception vector 14 to locate the appropriate handler through the IDT.

```mermaid
flowchart TD
    A["User Process<br/>Ring 3"]
    B["Instruction fetch prohibited"]
    C["CPU raises #PF"]
    D["Record fault address in CR2"]
    E["Use exception vector 14"]

    subgraph IDT["Interrupt Descriptor Table"]
        F["Entry 0 · Divide Error"]
        G["Entry 6 · Invalid Opcode"]
        H["Entry 13 · General Protection"]
        I["Entry 14 · Page Fault Handler"]
    end

    J["Enter Kernel Mode<br/>Ring 0"]
    K["Linux Page Fault Handler"]

    A --> B --> C --> D --> E
    E --> I
    I --> J --> K

    style A fill:#167448,color:#fff
    style B fill:#a33c3c,color:#fff
    style C fill:#a33c3c,color:#fff
    style D fill:#7048a8,color:#fff
    style I fill:#b36b16,color:#fff
    style J fill:#24558a,color:#fff
    style K fill:#24558a,color:#fff
```

### 5.1 What does Linux do next?

The Linux kernel investigates the fault and determines whether it can resolve it.

```mermaid
flowchart TD
    A["Linux Page Fault Handler"]
    B["Inspect fault address and error code"]
    C{"Can the fault be resolved?"}

    D["Resolve mapping or permission issue"]
    E["Resume execution"]

    F["Unresolved protection violation"]
    G["Generate SIGSEGV"]
    H["SEGV_ACCERR"]
    I{"Signal handled?"}
    J["User signal handler"]
    K["Default action<br/>Terminate process"]
    L["Possible core dump"]

    A --> B --> C
    C -->|"Yes"| D --> E
    C -->|"No"| F --> G --> H --> I
    I -->|"Yes"| J
    I -->|"No"| K --> L

    style D fill:#167448,color:#fff
    style E fill:#167448,color:#fff
    style F fill:#a33c3c,color:#fff
    style G fill:#a33c3c,color:#fff
    style K fill:#a33c3c,color:#fff
```

**For an ordinary unresolved user-space NX violation, Linux normally delivers `SIGSEGV` with `SEGV_ACCERR`, indicating invalid permissions for a mapped memory region. The default signal action terminates the process and may produce a core dump.**

## 6. The complete journey of a DEP violation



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

## 7. Everything  need to remember

| Component       | Responsibility                                       |
| --------------- | ---------------------------------------------------- |
| **EFER.NXE**    | Enables NX functionality                             |
| **NX**          | Prohibits instruction fetching                       |
| **RIP**         | Identifies instruction location                      |
| **CR3**         | Provides root page table base                        |
| **MMU**         | Translates addresses and enforces permissions        |
| **TLB**         | Caches translations and permissions                  |
| **CR2**         | Records faulting linear address                      |
| **#PF**         | Hardware page fault exception                        |
| **Error code**  | Describes the fault                                  |
| **IDT**         | Identifies the conventional exception handler        |
| **Kernel**      | Investigates and handles the fault                   |
| **SIGSEGV**     | Linux signal for an unresolved invalid memory access |
| **SEGV_ACCERR** | Indicates invalid permissions on mapped memory       |

**The CPU detects the violation. The kernel determines the response.**