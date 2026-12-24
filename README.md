# QYNTRA — Sovereign Multi-Agent Office (Synthetic Showcase)

> **Draft for review — not published.** This folder is a local-only staging draft.
> Everything here is conceptual or **100% synthetic**. It contains no core implementation code, no secrets and no private data.

**English** · [Español abajo](#español)

## What is QYNTRA?

QYNTRA is a design for a **sovereign, provider-independent multi-agent system**: a coordinated "office" of specialised AI agents that work on bounded missions, keep their knowledge in plain, portable files, and leave a verifiable audit trail for every step.

The goal is simple: the knowledge, the rules and the history belong to the owner, not to any single AI model or vendor. Models can be replaced; the nucleus stays.

## Design principles

- **Sovereign by default.** Designed for on-premise or dedicated infrastructure. Hosted or free-tier services are acceptable only for demos with synthetic data.
- **Provider independence.** State lives in plain Markdown and JSON under local version control, so any tool or agent that reads text can continue the work.
- **Bounded missions.** Every mission has a defined scope, limits and stop conditions. No unbounded loops.
- **Human approval for irreversible actions.** Spending money, publishing, deploying or changing accounts requires explicit owner approval.
- **Strict data separation.** Personal, third-party and employer data stay segregated; prototypes use synthetic data only.
- **Verifiable traceability.** Artifacts are hashed (SHA-256) and recorded in a hash-chained audit log.

## High-level architecture (4 layers)

| Layer | Name | Responsibility (conceptual) |
|---|---|---|
| 1 | Sovereign memory | The owner's knowledge base: plain-text notes and records, locally versioned, portable across tools. |
| 2 | Local orchestration | Receives missions, checks guardrails, routes work through bounded stages and records contracts between agents. |
| 3 | Governance and security boundaries | On-premise sovereignty, zero-trust handling of sensitive data, crypto-agility, independent verification and strict data segregation. |
| 4 | Low-cost transition infrastructure | Optional free-tier or static services used **only** for demonstrations with synthetic data. |

See [docs/architecture-overview.md](docs/architecture-overview.md) for the diagram.

## Bounded mission flow

```
mission request → guardrail check → coordination → specialist → verification → repository → audit receipt
```

A mission that fails a guardrail (for example, non-synthetic data or an action needing approval) is **blocked and logged** rather than executed.

The generic envelope and receipt format is described in [specs/bounded-mission-protocol.schema.json](specs/bounded-mission-protocol.schema.json).

## Synthetic verification

A synthetic sample report is provided in [examples/synthetic-test-report.json](examples/synthetic-test-report.json):

- **9 / 9** checks passing (schema validation, synthetic-only data, bounded limits, blocking of unapproved missions, stage order, independent verification, artifact hashing, audit-chain verification, tamper detection).
- An example **SHA-256 hash-chained audit log**, recomputable by anyone.

> The sample illustrates the *format and properties* being verified. It is not a release of the implementation.

## Repository contents

```
.
├── README.md
├── SECURITY.md
├── LICENSE                         # pending owner's license confirmation
├── docs/architecture-overview.md
├── specs/bounded-mission-protocol.schema.json
└── examples/synthetic-test-report.json
```

## Status

Early-stage concept showcase. No production deployment. Feedback from builders and developers is welcome once this draft is approved for publication.

## License

To be confirmed by the project owner (Apache-2.0 or MIT under consideration). See [LICENSE](LICENSE).

---

## Español

> **Borrador para revisión — no publicado.** Todo lo que hay aquí es conceptual o **100% sintético**.

QYNTRA es el diseño de un **sistema multiagente soberano e independiente del proveedor**: una «oficina» coordinada de agentes de IA especializados que trabajan en misiones acotadas, guardan su conocimiento en archivos planos y portables, y dejan un registro de auditoría verificable en cada paso.

**Principios:** soberanía por defecto (on-premise; servicios gratuitos solo para demos con datos sintéticos), independencia del proveedor (Markdown y JSON bajo control de versiones local), misiones acotadas sin bucles indefinidos, aprobación humana para acciones irreversibles, separación estricta de datos y trazabilidad verificable con SHA-256 encadenado.

**Cuatro capas:** (1) memoria soberana, (2) orquestación local, (3) límites de gobernanza y seguridad, (4) infraestructura de transición de bajo costo solo para demos.

**Flujo de misión acotada:** solicitud → revisión de guardarraíles → coordinación → especialista → verificación → repositorio → recibo de auditoría.

**Verificación sintética:** el ejemplo muestra 9/9 comprobaciones superadas y una cadena de auditoría SHA-256 de ejemplo, recalculable por cualquiera.

**Licencia:** pendiente de confirmación por la titular del proyecto.
