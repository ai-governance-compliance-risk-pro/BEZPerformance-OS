---
id: ADR-0001
title: Canonical Architecture Mapping
version: "1.0"
status: Approved
owner: "BP02 — OS Architecture"
decision_date: "2026-09-15"
approver: "Kate"
supersedes: null
related_findings: [XDR-001, XDR-002, XDR-004]
---

# ADR-0001 — Canonical Architecture Mapping

## Context

BP01 created the BEZPerformance Operating Map to explain the company through Foundation, Operating System, Capabilities, Products, Research, Delivery and Continuous Evolution.

BP02 later developed repository and knowledge-layer models using Foundation, Knowledge Domains, Agents, Platform and Operations, with governance acting across the system.

Both models are valuable, but they answer different questions. Treating both as competing folder trees creates ambiguity and currently blocks Foundation certification.

## Proposed Decision

Use two linked architectural views.

### Strategic Operating Map — owned by BP01

The BP01 Operating Map describes what the organization contains and how value and learning move through it. It remains the canonical strategic and business-semantic view.

It is not a mandatory one-to-one folder tree.

### Repository and Knowledge Architecture — owned by BP02

The repository uses five top-level responsibilities:

```text
BEZPerformance-OS/
├── Foundation/
├── Knowledge-Domains/
├── Agents/
├── Platform/
└── Operations/
```

- **Foundation** contains certified identity, principles, standards, architecture decisions, blueprints, CKTs and review records.
- **Knowledge-Domains** contains modular living knowledge, with explicit lifecycle and ownership.
- **Agents** contains agent definitions and operating contracts. Agents consume canonical knowledge and do not become the source of truth.
- **Platform** contains technical interfaces, infrastructure and integration specifications.
- **Operations** contains delivery operations, governance execution, roadmaps and review processes.

Governance is transverse: its records and procedures may live under Operations or Foundation according to permanence, but its rules apply across all five areas.

## Mapping

| BP01 strategic category | BP02 repository location or relationship |
|---|---|
| Foundation | Foundation |
| Operating System | Distributed across Foundation/Standards, Agents, Platform and Operations |
| Capabilities | Primarily Knowledge-Domains; their strategic definition remains in BP01 |
| Products | Product knowledge begins in Knowledge-Domains; implementation may use Platform; portfolio decisions remain BP01 |
| Research | Knowledge-Domains, using lifecycle states such as incubating, active and archive |
| Delivery | Operations |
| Continuous Evolution | Operations governance, reviews, decision records and versioned successors |

The mapping preserves conceptual meaning without duplicating content.

## Naming

The current filesystem displays `Agents`, while Git’s index initially recorded `AGENTS/.gitkeep` on a case-insensitive Mac filesystem. Before the next commit, BP02 selected `Agents` as the canonical spelling and performed a case-safe rename matching the other title-case top-level directories (implemented via AWQ-008).

`Knowledge-Domains` is retained for the current Foundation milestone. A later naming standard may replace it through a separate ADR; this decision does not rename it.

## Language policy

BP01 owns the language used for official company and strategic assets. BP02 owns the working language of technical documentation. Until a dedicated language decision is approved:

- strategic master content follows the BP01 language rule;
- technical architecture may remain in English;
- translations carry the same ID and version and identify their source language.

This removes the apparent conflict without declaring one universal language for every asset type.

## Canonical system name

Use **BEZPerformance-OS** as the canonical product and repository name. “Knowledge Operating System” describes its architectural nature. “Digital Operating System” is a broader explanatory term. Neither becomes a separate system.

## Consequences

- BP01 and BP02 no longer compete for one folder taxonomy.
- BP03 can reference BP02 for architecture and BP01 for strategic meaning.
- Earlier diagrams remain historical evidence.
- New structural changes require a versioned ADR.
- XDR-001 can close only when this proposal is approved and the affected CKT review records are updated.

## Alternatives Considered

1. Make the BP01 Operating Map the folder tree. Rejected because strategic categories overlap multiple technical responsibilities.
2. Discard the BP01 Operating Map. Rejected because it preserves the business and learning model.
3. Preserve both without a mapping. Rejected because it leaves ownership and navigation ambiguous.
4. Create one universal taxonomy for strategy, repository, product and workflow. Rejected because these are different architectural views.

## Approval

Status is **Approved** (Option 4 — Linked Architectural Views). Decision recorded on 2026-09-15 by Kate (Project Owner). XDR-001 is resolved in design. BP01 retains strategic and semantic authority; BP02 provides the complementary repository architecture (`Foundation/`, `Knowledge-Domains/`, `Agents/`, `Platform/`, `Operations/`); governance is transverse across all five areas without forming a competing sixth layer. Neither view supersedes or competes with the other.

