---
id: EXEC-ROADMAP-001
title: BEZPerformance-OS Execution Roadmap
version: "1.0"
status: DRAFT
owner: Operations
strategic_authority: BP01
operational_synthesis: MPG-001
human_owner: Project Owner (Kate)
created: "2026-09-16"
updated: "2026-09-16"
review_cadence: "On material strategy change; otherwise Orchestrator may propose operational reordering inside authorized strategy"
language_note: "Technical English in this file is local working language; subordinate to XDR-004 OPEN; not a project-wide language policy"
related_adr: [ADR-0001]
related_xdr: [XDR-004]
mpg_ref: BEZPerformance-OS-Master-Project-Goal-v1.0.md
authority_class_of_this_document: New recommendation implemented under AWQ-009 (ESC-AWQ003-01 approved); ESC-AWQ003-02 not approved; this file is not approved project law
implementation_authorized_scope: "AWQ-009 Operations Roadmap + AWQ Master files only"
---

# BEZPerformance-OS Execution Roadmap v1.0

This file is the **planning-horizons** layer. It translates approved MPG-001 operating intent into objectives and horizons. It does **not** authorize Observatory, Technology Radar, GRC, database/runtime/scheduler, Foundation certification, or Foundation Lock.

Durable operational record: Git portable Markdown. Cursor Projects is transient and must not override this file.

Authority stack (Architect brief AWQ-003 v2 §3.1, labeled **New recommendation**, not project law):

- Strategic source: BP01 CKT (uncertified)
- Operational strategic synthesis: [MPG-001](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md)
- Planning horizons: this Roadmap
- Governed executable work: [AWQ Master](../AWQ/Autonomous-Work-Queue-Master.md)
- Durable record: Git + portable Markdown/Obsidian
- Transient: Cursor Projects, session memory, agent store

Related: [ADR-0001](../../Foundation/Architecture/ADR-0001-Canonical-Architecture-Mapping.md), [XDR-004 (OPEN)](../../Foundation/Reviews/Foundation-Knowledge-Matrix.md).

## Review and update rules

- Only Kate (or a recorded delegate) changes horizons that alter strategy.
- Orchestrator may propose operational reordering inside authorized strategy.
- Material direction change → AWQ item `HUMAN_GATE`.
- History is append-only (see History section). Do not silently rewrite prior horizon decisions.
- This Roadmap document `status` is YAML `DRAFT`. That is **not** an AWQ item `status`.

## Objective status vocabulary (not AWQ status)

Per-objective `status` values: `planned` | `in_progress` | `blocked` | `done` | `deferred`.

These are **not** a substitute for AWQ `status` (`DRAFT`, `PROPOSED`, `AUTHORIZED`, `ACTIVE`, `NEEDS_VERIFICATION`, `BLOCKED`, `HUMAN_GATE`, `COMPLETE`, `CANCELLED`, `SUPERSEDED`).

## Priority order (MPG-001 §6)

1. system integrity
2. dependency unlocking
3. strategic value
4. evidence quality and knowledge requirements
5. impact relative to effort and risk
6. refinement

## Objectives

| objective_id | statement | mpg_section | horizon | depends_on | status | priority | adr_refs | xdr_refs | human_gate | decision_name | evidence_required | implementation_authorized |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OBJ-001 | Persist the operational planning chain Roadmap → Autonomous Work Queue as Git Markdown under `Operations/` | [§14](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | now | none (unlocks later operational routing) | done | 1 integrity; 2 dependency unlocking | ADR-0001 | XDR-004 | false | n/a (ESC-AWQ003-01 already approved for AWQ-009 files) | Published at Git SoT `1619c587a0f601a1c356b069c4003785cf8f7f7a`; files `Operations/Roadmaps/Execution-Roadmap-v1.0.md` and `Operations/AWQ/Autonomous-Work-Queue-Master.md`; Verifier attempt 1 and attempt 2 (published-state) `verified`/`complete` against AWQ-009 Requirement Manifest | true (AWQ-009 files only) |
| OBJ-002 | Keep published agent routing contracts operational without recertifying Foundation | [§15](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | now | OBJ-001 (planning record) | done | 1 integrity | ADR-0001 | XDR-004 | false | n/a | Git commit `9e80a9c` (AWQ-013 GATE-1 + GATE-5); do not recertify Foundation | true (already published; AWQ-009 must not rewrite `.cursor/agents/*`) |
| OBJ-003 | Preserve XDR-004 OPEN; do not establish a project-wide language policy | [§2](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | none | deferred | 1 integrity | ADR-0001 | XDR-004 | true | language policy / XDR-004 resolution | Separate human-authorized task; BP01-D07 not amended by this Roadmap | false |
| OBJ-004 | Foundation certification and Foundation Lock | [§2](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | evidence gates outside this Roadmap | deferred | 1 integrity | ADR-0001 | XDR-004 | true | Foundation certification / Lock | Separate authorized certification workflow; not AWQ-009 | false |
| OBJ-005 | Hygiene of stale ADR/VALIDATION/MPG YAML vs ADR-0001 Approved (record only; do not fix here) | [§2](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | human docs-hygiene authorization | deferred | 4 evidence | ADR-0001 | XDR-001, XDR-004 | true | docs hygiene scope | Separate human expansion; out of AWQ-009 | false |
| OBJ-006 | Observatory implementation | [§8](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | OBJ-001; human implementation authorization | deferred | 3 strategic value | ADR-0001 | XDR-004 | true | Observatory implementation | Separate authorized implementation; not this Roadmap | false |
| OBJ-007 | Continuous Intelligence implementation | [§8](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | OBJ-001; human implementation authorization | deferred | 3 strategic value | ADR-0001 | XDR-004 | true | Continuous Intelligence implementation | Separate authorized implementation | false |
| OBJ-008 | Technology & Knowledge Radar implementation | [§9](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | OBJ-001; human implementation authorization | deferred | 3 strategic value | ADR-0001 | XDR-004 | true | Radar implementation | Separate authorized implementation | false |
| OBJ-009 | GRC and Operational Intelligence engine implementation | [§11](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | OBJ-001; human implementation authorization | deferred | 3 strategic value | ADR-0001 | XDR-004 | true | GRC implementation | Separate authorized implementation | false |
| OBJ-010 | Database, runtime, or scheduler as operational memory | [§10](../../BEZPerformance-OS-Master-Project-Goal-v1.0.md) | later | future ADR if a sixth top-level or database is desired | deferred | 2 dependency unlocking | ADR-0001 | XDR-004 | true | database/runtime/scheduler | Separate architectural decision + human authorization | false |

Horizon values used: `now`, `next`, `later`. Dated windows are not claimed. No `next` row is populated because no additional Operations implementation is authorized beyond AWQ-009.

## History (append-only)

| date | change | actor |
|---|---|---|
| 2026-09-16 | Initial DRAFT Roadmap created under authorized AWQ-009 from verified Architect brief AWQ-003 v2 (New recommendation, not project law). ESC-AWQ003-02 remains unapproved. | Builder (ACTIVE AWQ-009) |
| 2026-09-16 | OBJ-001 `in_progress`→`done` to match published AWQ-009 implementation at `1619c58` after independent Verifier `verified`/`complete`. Schema/horizons unchanged. ESC-AWQ003-02 still unapproved. | Orchestrator |
