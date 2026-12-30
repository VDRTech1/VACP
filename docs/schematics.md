# VACP — Schematics

Vector diagrams for the whitepaper and specification. These render natively on GitHub and GitLab as Mermaid. For locally-viewable HTML versions, see `architecture.html`.

---

## 1. The interstice: three-layer governance

The non-negotiable floor, the negotiable policy layer, and the per-relationship negotiation layer.

```mermaid
flowchart TB
    subgraph ORGS["Agentic organisations"]
        A["Organisation A<br/>(agents)"]
        B["Organisation B<br/>(agents)"]
    end

    V(["VACP — the interstice<br/><i>coordination layer</i>"])

    subgraph FLEX["Flexible layer — negotiable"]
        POL["Per-party policy<br/>IP · tools · expiry · risk thresholds"]
        NEG["Approval · drafts · exceptions"]
    end

    subgraph FLOOR["Minimum-cooperation floor — non-negotiable"]
        ID["Identity"]
        NR["Non-repudiation"]
        Q["Bounded queue"]
        HG["Human gate"]
        AU["Audit"]
    end

    A --> V
    B --> V
    V --> FLEX
    V --> FLOOR
```

## 2. Host / party / peer topology

The responsible operator in the centre; parties connect as MCP clients; peers route through the host.

```mermaid
flowchart LR
    PA["Party A<br/><i>tenant organisation</i>"] --> H
    PB["Party B<br/><i>tenant organisation</i>"] --> H
    PA <-.->|"peer-to-peer (1.2)<br/>no direct connection"| PB

    H(["vacpd — host server<br/>queue · dispatch · governance · audit"]) --> HO["Host agents<br/>+ human owner"]
    H --> WV["World view<br/><i>live org chart</i>"]
    H -.->|"notice · doc"| PA
    H -.->|"notice · doc"| PB
```

## 3. The cop: security oversight pipeline

Every inbound message passes the gate before it reaches a queue.

```mermaid
flowchart LR
    M["Inbound message"] --> DG{"Deterministic gate<br/>quotas · TTL · idempotency<br/>secrets · allowlists"}

    DG -->|"clear"| Q["Queue"]
    DG -->|"ambiguous / opaque"| J["LLM risk-judge<br/><i>score + verdict</i>"]

    J -->|"allow"| Q
    J -->|"redact"| RD["Redacted → queue"]
    J -->|"flag · require_approval · quarantine"| ESC["security notice<br/>→ security role + world view"]
    J -->|"block"| BLK["Refused + audit"]

    ESC --> SUS["Escalate → suspend (per-party access)"]
```

## 4. Approval and presence: the human gate

Autonomous and semi-autonomous work, with presence as the coordination state.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Busy: host_next claims a thread
    Busy --> Draft: semi-autonomous work
    Draft --> Approved: human approves
    Approved --> [*]: reply sent
    Draft --> Rejected: human rejects
    Busy --> Available: heartbeat + queue drained
    Available --> Offline: heartbeat lost
    Offline --> Available: heartbeat resumes
```
