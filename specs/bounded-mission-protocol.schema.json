# Architecture overview (conceptual)

> Synthetic showcase. High-level concepts only; no implementation details.

## Diagram

```mermaid
flowchart TB
    Owner["Owner / decision maker<br/>(approves irreversible actions)"]

    subgraph L4["Layer 4 Â· Low-cost transition infrastructure (synthetic demos only)"]
        Demo["Static pages, forms, demos"]
    end

    subgraph L2["Layer 2 Â· Local orchestration"]
        Intake["Mission intake"]
        Guard["Guardrail check"]
        Coord["Coordination"]
        Spec["Specialist"]
        Verif["Independent verification"]
        Repo["Repository / record"]
        Intake --> Guard
        Guard -- "passes" --> Coord --> Spec --> Verif --> Repo
        Guard -- "fails" --> Block["Blocked and logged"]
    end

    subgraph L1["Layer 1 Â· Sovereign memory"]
        Mem["Plain-text knowledge base<br/>(Markdown / JSON, local version control)"]
    end

    subgraph L3["Layer 3 Â· Governance and security boundaries"]
        Gov["On-premise sovereignty Â· zero trust Â· crypto-agility<br/>independent review Â· strict data segregation"]
    end

    Audit["Hash-chained audit log (SHA-256)"]

    Owner --> Intake
    Owner -. approves .-> Guard
    Repo --> Mem
    Coord --> Audit
    Spec --> Audit
    Verif --> Audit
    Repo --> Audit
    Gov -. constrains .-> L2
    Gov -. constrains .-> L4
    L4 -. "reads only approved, synthetic outputs" .-> Mem
```

## The four layers

### Layer 1 â€” Sovereign memory
The long-term knowledge of the office: decisions, missions, results and documentation kept as plain Markdown and JSON files under local version control. Because the format is plain text, the knowledge can move between tools and models without lock-in, and the owner keeps the master copy and backups.

### Layer 2 â€” Local orchestration
The coordination layer. It receives a mission envelope, checks it against guardrails, and routes it through four bounded stages:

1. **Coordination** â€” clarifies scope, limits and expected deliverables.
2. **Specialist** â€” produces the deliverable within the mission limits.
3. **Verification** â€” an independent role reviews the deliverable.
4. **Repository** â€” records the approved result and issues an audit receipt.

Missions that fail a guardrail are blocked and logged.

### Layer 3 â€” Governance and security boundaries
The rules every other layer must respect:

- **On-premise sovereignty** for production and sensitive workloads.
- **Zero trust**: sensitive data is not sent to external models; keys stay in the owner's custody.
- **Crypto-agility**: readiness to adopt standardised post-quantum algorithms (for example NIST ML-KEM and ML-DSA) and strong encryption at rest.
- **Verifiable traceability**: every decision and deliverable is versioned, hashed and independently reviewed.
- **Open, auditable co-creation** with public institutions, academia, companies and communities.
- **Strict data segregation** between personal, third-party and organisational contexts.

### Layer 4 â€” Low-cost transition infrastructure
Optional free-tier or static services that can host demos, forms or public pages. They are used **only** with synthetic data and never as the system of record.

## Bounded missions

A bounded mission declares:

- a clear objective and deliverables,
- limits (maximum steps, time budget, zero unapproved spend),
- the data class (synthetic by default),
- actions that require owner approval,
- stop conditions.

This keeps agents productive without unbounded loops or unauthorised side effects.

## Audit receipt

At the end of a mission, the repository stage issues a receipt listing produced artifacts with their SHA-256 digests, the verification outcome, and the head of the hash-chained audit log. Anyone holding the artifacts can recompute the hashes and detect tampering.
