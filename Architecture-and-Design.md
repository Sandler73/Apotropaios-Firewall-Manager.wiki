# Architecture and Design

## Table of Contents

- [System Overview](#system-overview)
- [Layered Architecture](#layered-architecture)
- [Component Dependency Graph](#component-dependency-graph)
- [Rule Lifecycle State Machine](#rule-lifecycle-state-machine)
- [Firewall Backend Dispatch](#firewall-backend-dispatch)
- [Data Flow: Rule Creation](#data-flow-rule-creation)
- [Data Flow: Detection](#data-flow-detection)
- [Backup and Recovery Architecture](#backup-and-recovery-architecture)
- [Security Architecture](#security-architecture)
- [File System Layout](#file-system-layout)
- [Design Principles](#design-principles)

---

## System Overview

Apotropaios follows a layered architecture where upper layers depend on lower layers but never the reverse. The system is designed as a set of bash library modules sourced in dependency order by the main entry point.

```mermaid
graph TB
    subgraph "User Interface Layer"
        CLI["CLI Parser<br/>apotropaios.sh"]
        MENU["Interactive Menu<br/>menu_main.sh"]
    end

    subgraph "Orchestration Layer"
        RE["Rule Engine<br/>rule_engine.sh"]
        RI["Rule Index<br/>rule_index.sh"]
        RS["Rule State<br/>rule_state.sh"]
        RIM["Rule Import/Export<br/>rule_import.sh"]
        BK["Backup<br/>backup.sh"]
        RST["Restore<br/>restore.sh"]
        IMM["Immutable<br/>immutable.sh"]
        INS["Installer<br/>installer.sh"]
    end

    subgraph "Firewall Abstraction Layer"
        FWC["Common Dispatch<br/>common.sh"]
        FWD["firewalld.sh"]
        IPS["ipset.sh"]
        IPT["iptables.sh"]
        NFT["nftables.sh"]
        UFW["ufw.sh"]
    end

    subgraph "Detection Layer"
        OSD["OS Detect<br/>os_detect.sh"]
        FWD2["FW Detect<br/>fw_detect.sh"]
    end

    subgraph "Core Foundation"
        CON["Constants<br/>constants.sh"]
        LOG["Logging<br/>logging.sh"]
        ERR["Error Handling<br/>errors.sh"]
        VAL["Validation<br/>validation.sh"]
        SEC["Security<br/>security.sh"]
        UTL["Utilities<br/>utils.sh"]
    end

    CLI --> MENU
    CLI --> RE
    MENU --> RE
    MENU --> BK
    MENU --> INS

    RE --> RI
    RE --> RS
    RE --> FWC
    RIM --> RE
    BK --> FWD2
    RST --> BK
    IMM --> BK
    INS --> OSD

    FWC --> FWD
    FWC --> IPS
    FWC --> IPT
    FWC --> NFT
    FWC --> UFW

    OSD --> CON
    FWD2 --> OSD
    FWC --> FWD2
    RE --> VAL
    BK --> SEC
    INS --> FWD2

    FWD --> VAL
    IPS --> VAL
    IPT --> VAL
    NFT --> VAL
    UFW --> VAL

    LOG --> CON
    ERR --> LOG
    VAL --> LOG
    SEC --> ERR
    UTL --> LOG

    style CLI fill:#4a90d9,color:#fff
    style MENU fill:#4a90d9,color:#fff
    style RE fill:#e67e22,color:#fff
    style FWC fill:#27ae60,color:#fff
    style CON fill:#8e44ad,color:#fff
    style LOG fill:#8e44ad,color:#fff
    style SEC fill:#8e44ad,color:#fff
```

---

## Layered Architecture

The framework enforces strict layering. Each layer may only depend on the layer directly beneath it and the Core Foundation.

```mermaid
graph LR
    subgraph "Layer 5: UI"
        A["apotropaios.sh + menu_main.sh"]
    end
    subgraph "Layer 4: Orchestration"
        B["rule_engine + backup + installer"]
    end
    subgraph "Layer 3: Backends"
        C["common.sh + 5 backends"]
    end
    subgraph "Layer 2: Detection"
        D["os_detect + fw_detect"]
    end
    subgraph "Layer 1: Core"
        E["constants + logging + errors + validation + security + utils"]
    end

    A --> B
    B --> C
    C --> D
    D --> E

    style A fill:#3498db,color:#fff
    style B fill:#e67e22,color:#fff
    style C fill:#27ae60,color:#fff
    style D fill:#f39c12,color:#fff
    style E fill:#8e44ad,color:#fff
```

---

## Component Dependency Graph

This shows the exact source ordering required for the framework to initialize correctly.

```mermaid
flowchart TD
    constants.sh --> logging.sh
    logging.sh --> errors.sh
    constants.sh --> validation.sh
    logging.sh --> validation.sh
    errors.sh --> security.sh
    logging.sh --> security.sh
    constants.sh --> utils.sh
    logging.sh --> utils.sh

    utils.sh --> os_detect.sh
    validation.sh --> os_detect.sh
    os_detect.sh --> fw_detect.sh

    fw_detect.sh --> common.sh
    common.sh --> iptables.sh
    common.sh --> nftables.sh
    common.sh --> firewalld.sh
    common.sh --> ufw.sh
    common.sh --> ipset.sh

    security.sh --> rule_index.sh
    rule_index.sh --> rule_state.sh
    rule_state.sh --> rule_engine.sh
    common.sh --> rule_engine.sh
    rule_engine.sh --> rule_import.sh

    security.sh --> backup.sh
    fw_detect.sh --> backup.sh
    backup.sh --> restore.sh
    backup.sh --> immutable.sh
    os_detect.sh --> installer.sh
    backup.sh --> installer.sh

    rule_engine.sh --> menu_main.sh
    backup.sh --> menu_main.sh
    installer.sh --> menu_main.sh

    menu_main.sh --> apotropaios.sh

    style constants.sh fill:#8e44ad,color:#fff
    style logging.sh fill:#8e44ad,color:#fff
    style security.sh fill:#8e44ad,color:#fff
    style common.sh fill:#27ae60,color:#fff
    style rule_engine.sh fill:#e67e22,color:#fff
    style apotropaios.sh fill:#3498db,color:#fff
```

---

## Rule Lifecycle State Machine

Every rule created by Apotropaios follows this state machine:

```mermaid
stateDiagram-v2
    [*] --> Validating: rule_create()
    Validating --> Applied: Validation passes
    Validating --> [*]: Validation fails

    Applied --> Active: Backend confirms
    Applied --> [*]: Backend rejects

    Active --> Inactive: rule_deactivate()
    Active --> Removed: rule_remove()
    Active --> Expired: TTL expires

    Inactive --> Active: rule_activate()
    Inactive --> Removed: rule_remove()

    Expired --> Active: Timer extended
    Expired --> Removed: rule_remove()

    Removed --> [*]

    note right of Active
        Rule is enforced by the
        firewall backend. Tracked
        in index with UUID.
    end note

    note right of Expired
        Automatic transition when
        TTL reaches zero. Rule
        removed from backend,
        retained in index.
    end note
```

---

## Firewall Backend Dispatch

The common dispatch layer routes operations to the active backend using the adapter pattern.

```mermaid
sequenceDiagram
    participant User
    participant Menu as Menu/CLI
    participant RE as Rule Engine
    participant FWC as fw_dispatch()
    participant Backend as Active Backend

    User->>Menu: Create rule (port 443, tcp, accept)
    Menu->>RE: rule_create(params)
    RE->>RE: Validate all parameters
    RE->>RE: Generate UUID
    RE->>FWC: fw_add_rule(params)
    FWC->>FWC: Lookup: fw_{backend}_add_rule
    FWC->>Backend: fw_iptables_add_rule(params)
    Backend->>Backend: Build command args array
    Backend->>Backend: Execute: iptables -A INPUT ...
    Backend-->>FWC: Success/Failure
    FWC-->>RE: Return code
    RE->>RE: Add to rule_index
    RE->>RE: Set rule_state
    RE-->>Menu: Rule ID
    Menu-->>User: Rule created: abc-def-123
```

---

## Data Flow: Rule Creation

```mermaid
flowchart LR
    subgraph "Input"
        UI["User Input"]
    end

    subgraph "Validation"
        V1["validate_port()"]
        V2["validate_ip()"]
        V3["validate_protocol()"]
        V4["validate_rule_action()"]
        V5["sanitize_input()"]
    end

    subgraph "Processing"
        UUID["Generate UUID"]
        CMT["Tag: apotropaios:UUID"]
        CMD["Build command args"]
    end

    subgraph "Application"
        FW["Firewall Backend"]
        IDX["Rule Index File"]
        ST["Rule State File"]
    end

    UI --> V1 & V2 & V3 & V4 & V5
    V1 & V2 & V3 & V4 & V5 --> UUID
    UUID --> CMT
    CMT --> CMD
    CMD --> FW
    UUID --> IDX
    UUID --> ST

    style UI fill:#3498db,color:#fff
    style FW fill:#27ae60,color:#fff
    style IDX fill:#e67e22,color:#fff
    style ST fill:#e67e22,color:#fff
```

---

## Data Flow: Detection

```mermaid
flowchart TD
    subgraph "OS Detection"
        R1["/etc/os-release"]
        R2["/etc/lsb-release"]
        R3["/etc/redhat-release"]
        R4["uname -s"]
    end

    subgraph "Identification"
        P["Parse ID, NAME, VERSION"]
        F["Determine Family"]
        M["Map Package Manager"]
    end

    subgraph "FW Detection"
        C1["command -v firewall-cmd"]
        C2["command -v ipset"]
        C3["command -v iptables"]
        C4["command -v nft"]
        C5["command -v ufw"]
    end

    subgraph "Version/Status"
        VER["Extract version string"]
        RUN["Check systemctl/proc"]
        EN["Check enabled at boot"]
    end

    subgraph "Results"
        OS["OS_DETECTED_* globals"]
        FW["FW_DETECTED_* arrays"]
    end

    R1 -->|"preferred"| P
    R2 -->|"fallback 1"| P
    R3 -->|"fallback 2"| P
    R4 -->|"fallback 3"| P

    P --> F --> M --> OS

    C1 & C2 & C3 & C4 & C5 --> VER
    VER --> RUN --> EN --> FW

    style R1 fill:#27ae60,color:#fff
    style OS fill:#e67e22,color:#fff
    style FW fill:#e67e22,color:#fff
```

---

## Backup and Recovery Architecture

```mermaid
flowchart TD
    subgraph "Trigger"
        MAN["Manual backup"]
        AUTO["Auto restore point"]
        IMM["Immutable snapshot"]
    end

    subgraph "Collection"
        IPT["iptables-save"]
        NFT["nft list ruleset"]
        FWD["firewall-cmd --list-all-zones"]
        UFW["ufw status"]
        IPS["ipset save"]
        RUL["Rule index + state files"]
    end

    subgraph "Packaging"
        STG["Staging directory"]
        MF["manifest.json"]
        TAR["tar -czf archive.tar.gz"]
        SHA["sha256sum > .sha256"]
    end

    subgraph "Storage"
        DIR["data/backups/"]
        IMMDIR["data/backups/immutable/"]
        RET["Retention: max 20"]
    end

    MAN & AUTO --> IPT & NFT & FWD & UFW & IPS & RUL
    IPT & NFT & FWD & UFW & IPS & RUL --> STG
    STG --> MF --> TAR --> SHA
    TAR --> DIR --> RET
    IMM --> TAR
    SHA -->|"chattr +i"| IMMDIR

    style AUTO fill:#e67e22,color:#fff
    style IMM fill:#c0392b,color:#fff
    style SHA fill:#8e44ad,color:#fff
```

---

## Security Architecture

```mermaid
flowchart TD
    subgraph "Input Boundary"
        IN["All User Input"]
        WL["Whitelist Validation<br/>25+ validators"]
        SAN["sanitize_input()<br/>Remove metacharacters"]
        LEN["Length enforcement<br/>Max 4096 chars"]
    end

    subgraph "Processing Controls"
        ARG["Command arg arrays<br/>No string interpolation"]
        PATH["Path traversal<br/>rejection"]
        PERM["File permissions<br/>600/700"]
        LOCK["Advisory locking<br/>Stale detection"]
    end

    subgraph "Output Controls"
        MASK["Log sanitization<br/>Mask passwords/tokens"]
        CHK["SHA-256 checksums<br/>Integrity verification"]
        SCRUB["Variable scrubbing<br/>On exit cleanup"]
        IMATTR["chattr +i<br/>Immutable snapshots"]
    end

    IN --> WL --> SAN --> LEN
    LEN --> ARG & PATH
    ARG --> PERM & LOCK
    PERM --> MASK & CHK & SCRUB & IMATTR

    style IN fill:#c0392b,color:#fff
    style WL fill:#27ae60,color:#fff
    style MASK fill:#8e44ad,color:#fff
    style IMATTR fill:#8e44ad,color:#fff
```

---

## File System Layout

```
apotropaios/
├── apotropaios.sh                  # Entry point (Layer 5)
├── Makefile                        # Build/test/install
├── .shellcheckrc                   # Linter config
├── conf/
│   └── apotropaios.conf            # Default configuration
├── lib/
│   ├── core/                       # Layer 1: Foundation
│   │   ├── constants.sh            #   Readonly constants, patterns, exit codes
│   │   ├── logging.sh              #   Structured logging, FD tracking, rotation
│   │   ├── errors.sh               #   Signal traps, cleanup stack, retry
│   │   ├── validation.sh           #   25+ whitelist validators
│   │   ├── security.sh             #   UUID, checksums, locking, scrubbing
│   │   └── utils.sh                #   Timestamps, arrays, formatting
│   ├── detection/                  # Layer 2: Discovery
│   │   ├── os_detect.sh            #   4-method OS identification
│   │   └── fw_detect.sh            #   5-backend version/status detection
│   ├── firewall/                   # Layer 3: Backends
│   │   ├── common.sh               #   Dispatch interface (adapter pattern)
│   │   ├── firewalld.sh            #   firewall-cmd backend
│   │   ├── ipset.sh                #   ipset + iptables integration
│   │   ├── iptables.sh             #   iptables-save/restore backend
│   │   ├── nftables.sh             #   nft backend with table/chain mgmt
│   │   └── ufw.sh                  #   ufw simple + extended syntax
│   ├── rules/                      # Layer 4: Orchestration (rules)
│   │   ├── rule_engine.sh          #   Lifecycle: create/remove/activate
│   │   ├── rule_index.sh           #   Persistent UUID-tracked index
│   │   ├── rule_state.sh           #   TTL tracking, expiry detection
│   │   └── rule_import.sh          #   Config file import/export
│   ├── backup/                     # Layer 4: Orchestration (backup)
│   │   ├── backup.sh               #   Timestamped archives, retention
│   │   ├── restore.sh              #   Restoration with safety backup
│   │   └── immutable.sh            #   chattr +i snapshots
│   ├── install/                    # Layer 4: Orchestration (install)
│   │   └── installer.sh            #   Package install/update/configure
│   └── menu/                       # Layer 5: UI
│       └── menu_main.sh            #   Interactive menus, rule wizard, expiry monitor
├── data/
│   ├── logs/                       # Per-execution log files
│   ├── rules/                      # Rule index + state files
│   └── backups/                    # Backup archives + immutable/
│       └── immutable/              # chattr +i protected snapshots
├── tests/
│   ├── helpers/test_helper.bash    # BATS test infrastructure
│   ├── unit/                       # Pure function tests
│   └── integration/                # Multi-function flow tests
├── docs/
│   └── wiki/                       # GitHub wiki pages
└── .github/workflows/
    ├── ci.yml                      # 7-platform CI matrix
    └── release.yml                 # Release automation
```

---

## Design Principles

1. **Defense in Depth** — Multiple overlapping security controls at every layer
2. **Least Privilege** — Operations request minimum necessary permissions
3. **Fail Secure** — Errors default to deny; cleanup handlers always fire
4. **Secure by Default** — Restrictive umask (077), file permissions (600/700)
5. **Zero Dependencies** — Pure bash 4.0+ with only core system utilities
6. **Source Guard** — All modules prevent double-sourcing; main entry has BATS guard
7. **Whitelist Validation** — All input validated against positive patterns; everything not permitted is rejected
8. **Idempotent Cleanup** — Signal handlers are safe to call multiple times
9. **Atomic Operations** — File writes use temp + rename; lock files use noclobber
10. **Structured Logging** — Every operation logged with timestamp, level, context, and correlation ID
