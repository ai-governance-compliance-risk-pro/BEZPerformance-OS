---
id: ADR-0002
title: Hybrid Autonomous Execution & Resilience Architecture
version: "1.0"
status: Approved
owner: "BP02 — OS Architecture"
decision_date: "2026-09-20"
approver: "Kate"
supersedes: null
related_adr: [ADR-0001]
related_xdr: [XDR-004]
related_esc: [ESC-AWQ003-02]
awq_design_task: AWQ-016
run_id: awq-016-adr0002-hybrid-execution-architecture-design
design_artifact_sha256: "f9629e5434cc744ad243eb6122a8cdbc50f77b3b5fa48a083f3469cb90667ea9"
requirement_manifest_sha256: "467c78a7da0bb70005e9dfb470dc1228fe88db1ea9d336d3bdfa6b3674a61786"
implementation_authorized: false
mva1_implementation_authorized: false
mva2_authorized: false
mva3_authorized: false
---

# ADR-0002 — Hybrid Autonomous Execution & Resilience Architecture

**Status label:** Existing approved (architectural decision only). Project Owner Kate approved ADR-0002 on 2026-09-20. AWQ-016 DESIGN verification is not implementation authorization.

**Does not authorize:** MVA-1/MVA-2/MVA-3 implementation; runtime loops; LangGraph/n8n; Cloud Agents; VMs/workers; external model integrations; backups; CI; Radar; GRC; Supabase; OBJ-003–010; Foundation certification; Foundation Lock.

**Does not override:** ADR-0001 Approved mapping; ESC-AWQ003-02 official operating model; AWQ ten-state taxonomy; OBJ-003–010 Human Gates; XDR-004 OPEN.

## Context / problem

ESC-AWQ003-02 already binds: MPG-001 → Strategic Objectives → Execution Roadmap → Autonomous Work Queue → Governed Execution → Verification → Learning → Replanning, with Git as durable Source of Truth and Cursor Projects as transient coordination.

What remains unspecified as architecture is *where* an authorized unit of work may run, how capability classes replace named vendors, how cost may influence routing without lowering assurance, how failover works without a second SoT, and how autonomy levels stop.

Informal hybrid use of local checkout, remotes, chats, and models can create a second Source of Truth, silent authority expansion, unbounded loops, provider lock-in, unnecessary remote dependence, unnecessary compute, or reduced verification.

## Proposed Decision

The Project Owner approved the minimum rules below as architecture for routing work across *replaceable capability classes*, not across brands.

MVA-1 is eligible only as a separately governed future IMPLEMENT candidate. This approval does not start MVA-1. MVA-2 and MVA-3 remain NOT AUTHORIZED.

### 1. Autonomy levels

No level may expand its own authority.

| Level | Name | Permissions | Persistence rights | Prohibited | Human Gates | STOP |
|---|---|---|---|---|---|---|
| L0 | Observe | Read Git, working copy, published ops records; compare identities; detect stale locators | None to durable Git; transient notes only in non-SoT stores | Write SoT; invent evidence; authorize work | None required for read | Identity mismatch → STOP_BLOCKED |
| L1 | Plan | Generate/prioritize *proposals*; draft AWQ/ADR text in transient or designated design store | Design artifacts outside Git unless a DESIGN item explicitly allows a Git draft path | Persist AWQ as ACTIVE/COMPLETE in Git as if authorized; approve ADR; start L2/L3 | Architecture/scope proposals remain unapproved | Material new authority → STOP_GATE |
| L2 | Authorized Execute | Perform only `AUTHORIZED` AWQ work in the classes named by that item | Writes allowed only as that item specifies (often working tree; commit/push only if the item says so) | Self-authorize; skip Verifier; raise class; push unless authorized | Destructive Git, publication, security, infra | Preflight fail → STOP_BLOCKED; new material decision → STOP_GATE |
| L3 | Governed Autonomous Loop | Repeat the control graph *inside* an already authorized envelope (named AWQ/objective, ceilings, classes) | Same as L2 plus only the persist boundary of that envelope | Infinite loop; open OBJ-003–010; certify; Lock; expand envelope | Any envelope expansion | Ceiling → STOP_LOOP; missing evidence → STOP_BLOCKED; authority → STOP_GATE; success → STOP_DONE |

### 2. Governed execution graph (workflow, not runtime)

Conceptual control graph (aligns ESC cycle; adds Route/Persist as explicit nodes):

Observe → Generate → Prioritize → Route → Execute → Verify → Persist → Learn → Replan → Observe

This is a **workflow graph**. This ADR **approves no runtime engine**, scheduler, graph framework, or implementation.

| Branch | Behavior |
|---|---|
| PASS | Advance to next node in the authorized envelope |
| FAIL | Classify defect vs evidence vs gate; do not raise class |
| BLOCKED | STOP_BLOCKED; do not invent evidence |
| HUMAN_GATE | STOP_GATE; persist question; no silent continue |
| RETRY | Only if Verifier permits return to Execute and attempt < ceiling |
| FALLBACK | Only to an already-authorized equivalent *capability class*, never a higher class, never a new provider authority |
| COMPLETE | Verifier-controlled STOP_DONE for the item; not ADR approval |

### 3. Capability classes (not providers)

| Class | Meaning |
|---|---|
| A | deterministic/local (hash, git, link check, exact transform) |
| B | lightweight reasoning (classification, small drafts) |
| C | high reasoning (architecture, contradiction analysis) |
| D | long-running / parallel / remote |
| E | structured persistent operational data |

A provider/tool may implement one or more classes. Routing keys off required class, not brand. Named tools in this ADR are CURRENT examples only.

### 4. Routing model

Minimum routing inputs: determinism; complexity; risk; duration; data sensitivity; cost; required assurance; execution availability; verification requirements.

**MINIMUM SUFFICIENT COMPUTE + MAXIMUM REQUIRED ASSURANCE.**

Cost may reduce compute expenditure (prefer A over D when both could finish the *compute*). Cost may NOT reduce mandatory assurance (Verifier independence, preflight, Human Gates, fail-closed).

Default: if determinism high and sensitivity/risk covered by local files → class A. Architecture/material design → class C. Parallel/remote only if the authorized item names D. Class E only after a future approved ADR + OBJ-010 authorization.

### 5. Source of Truth hierarchy

| Layer | Role |
|---|---|
| Local project folder | Working copy |
| Git | Durable governance/history Source of Truth |
| Git remote (CURRENT example: GitHub) | Replica/publication; not sole backup; not independent authority |
| Knowledge interface (CURRENT example: Obsidian) | Navigation over the same Markdown; not second SoT |
| Transient coordination (CURRENT examples: Cursor Projects, chats, agent stores) | Context only; Git wins on disagreement |
| Reasoning models | Replaceable intelligence; never durable authority |
| Future operational database | Structured runtime/telemetry; not governance authority unless a future *approved* ADR changes that boundary |

### 6. Synchronization

- local ↔ Git: commits are the durable write; dirty tree is unpublished working copy.
- Git ↔ Git remote: publication is fast-forward (or other human-authorized method); not force by agents.
- Knowledge interface ↔ repository: same files; interface adds no canonical bytes.
- Transient context ↔ Git: preflight `HEAD`/`origin`/cleanliness; Git wins.
- Remote worker ↔ baseline: identity preflight before any write; **stale checkout must not write authoritative history**; no silent merge of competing states. Conflict → STOP_GATE or STOP_BLOCKED, not auto-resolve.

### 7. Autonomous loop safety

Every autonomous loop MUST declare: explicit scope; trigger; authorized capability classes; maximum attempts; maximum remediation count; verification requirements; persistence boundary; STOP conditions; Human Gate escalation.

Infinite loops are prohibited. Default ceilings (unless the authorized item states otherwise, and never unbounded): Orchestrator `remediation_retry` max 2; `handoff_retry` max 1 (AWQ-013 published protocol). L3 may not exceed the item ceiling.

### 8. Retry / STOP

Preserve outcomes: STOP_DONE, STOP_GATE, STOP_BLOCKED, STOP_LOOP, and fail-closed.

Flow: failure → classify → eligible remediation? → bounded retry → independent verification → fallback if authorized → STOP or Human Gate.

Failure must NOT automatically escalate execution class. Example: class A local failure must not automatically cause class D remote/Cloud execution.

### 9. Failover (CURRENT / PROPOSED / FUTURE)

| Event | CURRENT | APPROVED architecture (implementation not authorized) | FUTURE (not authorized) |
|---|---|---|---|
| Remote class D unavailable | Do the work locally when the item is class A/C local; Cloud-PROHIBITED items stay local | Same class fallback only if item allows | Self-hosted workers |
| Reasoning provider unavailable | Human may switch a model in the same session | Equivalent class B/C provider if the item allows substitution | Local model |
| Git remote unavailable | Local Git continues; publication waits | Publication deferred Human Gate | Second remote |
| Internet unavailable | Local Git/Markdown/class A | Same | Local snapshots of E |
| Workstation unavailable | Recover via Git remote clone + any independent backup the Owner already has | Documented restore principles | Designed independent backup |
| Future DB unavailable | N/A (not implemented) | N/A | Governance remains in Git independently |

Do not claim unimplemented capabilities as current.

### 10. Sovereignty / recovery

Version Control ≠ Backup ≠ Operational Database ≠ Knowledge Interface ≠ Execution Environment ≠ Reasoning Provider.

Reconstructability principles (no backup configuration in this task): a Git clone plus Markdown readers suffice to recover governed documents without Cursor, without Obsidian, and without a specific reasoning provider. Independent backup is a Human Gate to *configure later* (MVA-2), not this ADR’s implementation.

### 11. Graph state (conceptual; no schema)

| Field | Primary store |
|---|---|
| task_id | durable Git governance (AWQ instance) |
| run_id | durable Git and/or design-store record of the run |
| current_node | ephemeral runtime; optional future structured ops |
| previous_node | ephemeral / future ops |
| status | durable Git (AWQ `status`) |
| attempt | durable Git / run record |
| manifest_hash | durable Git or immutable store path recorded in Git |
| artifact_hash | durable Git or verification record |
| assigned_capability_class | durable Git (item execution class) |
| execution_location | ephemeral / future ops; Git may record class not brand |
| verification_state | durable Git / verifier report identity |
| failure_reason | durable Git history / future ops |
| next_transition | ephemeral; durable when written as AWQ history |
| timestamps | durable Git history; future ops for telemetry |

No database or schema is implemented.

### 12. Specialized loop envelopes (not activated)

| Envelope | Map (repository evidence) | Activation |
|---|---|---|
| Planning Loop | ESC + AWQ L1 | Not activated by this ADR |
| Execution Loop | AWQ L2 ACTIVE | Only authorized items |
| Verification Loop | AWQ Verifier | Required; not a new runtime |
| Continuous Learning Loop | OBJ-007 deferred | Human Gate; not bypassed |
| Knowledge Loop | MPG knowledge memory; Foundation | No cert/Lock |
| Research Loop | MPG §8 Observatory OBJ-006 | Deferred |
| Technology Radar Loop | MPG §9 / OBJ-008 | Deferred |
| GRC / Regulatory Intelligence Loop | MPG §11 / OBJ-009 | Deferred |
| Recovery / Resilience Loop | this ADR MVA-2 + Human backup gate | Not configured here |

This ADR does not bypass OBJ-003–010 Human Gates.

### 13. MVA phasing

**MVA-1** (smallest with CURRENT capabilities; only MVA-1 is the intended first implementation *candidate* after a future approval + IMPLEMENT AWQ): explicit routing policy; local deterministic preflight; execution classification A–C on items; bounded retries; STOP routing; Human Gates; independent verification; no new infrastructure unless proven necessary.

**MVA-2** (NOT implicitly authorized): failover tables in Operations; recovery runbook; independent backup *design*; stronger cost accounting.

**MVA-3** (NOT implicitly authorized): scheduler; structured operational state (class E); workers; VM; continuous loops; Continuous Intelligence.

### 14. Human authority

Kate remains Project Owner.

Human Gates (minimum): ADR approval; architecture authority; Foundation certification; Foundation Lock; destructive Git operations; infrastructure adoption; provider adoption with material consequences; database architecture; material recurring cost; security-sensitive actions; governance changes; authorization boundaries.

No agent, model, graph, or loop may approve its own authority expansion.

### 15. Provider independence

This ADR does not architect BEZPerformance around Cursor, Grok, ChatGPT, Supabase, GitHub, or any future provider when a capability abstraction is sufficient.

CURRENT examples: Git hosting may be GitHub; knowledge UI may be Obsidian; class C session may be a Cursor local agent; class D may be a Cursor Cloud Agent when an item allows it.

Substitution of any named example must remain possible without rewriting governance.

### 16. MVA-1 future acceptance tests

If a later IMPLEMENT AWQ is authorized against an *approved* ADR-0002, Verifier SHALL be able to test:

- deterministic work routes locally (class A);
- stale remote checkout cannot write;
- unauthorized execution cannot proceed;
- retry ceiling produces STOP_LOOP;
- missing evidence produces STOP_BLOCKED;
- authority decision produces STOP_GATE;
- successful bounded execution produces STOP_DONE;
- provider failure does not silently escalate authority;
- cost optimization does not reduce assurance;
- Git remains authoritative;
- Human Gate cannot be bypassed;
- recovery without Cursor is conceptually possible (clone + Markdown).

These tests are not executed by this approval. They apply only if a later IMPLEMENT AWQ for MVA-1 is separately authorized.

### 17. Non-goals (this ADR does NOT authorize)

- runtime graph implementation
- graph framework selection
- LangGraph or equivalent
- n8n workflows
- VM creation
- self-hosted workers
- Supabase
- database implementation
- scheduler
- Continuous Intelligence
- Technology Radar execution
- GRC runtime
- external backup configuration
- provider integrations
- changes to existing agent contracts
- Foundation certification
- Foundation Lock
- OBJ-003–010 implementation

## Consequences

Positive: routing becomes inspectable; vendors stay examples; fail-closed and SoT hierarchy stay aligned with ESC-AWQ003-02.

Negative / residual: MVA-2/3 still need separate authorization; class E remains gated by OBJ-010; XDR-004 remains OPEN; Cloud clone lag remains an operational fact (CURRENT).

## Approval provenance

- Design task: AWQ-016 `AWQ-016-adr0002-hybrid-execution-architecture-design` COMPLETE / STOP_GATE (DESIGN-ONLY)
- Verified design artifact SHA-256: `f9629e5434cc744ad243eb6122a8cdbc50f77b3b5fa48a083f3469cb90667ea9`
- AWQ-016 Requirement Manifest SHA-256: `467c78a7da0bb70005e9dfb470dc1228fe88db1ea9d336d3bdfa6b3674a61786`
- Approval: Project Owner Kate, 2026-09-20
- Parent Git baseline at registration: `aeca8f90f2d933593c08a724b7ce0eb29c482bda`
