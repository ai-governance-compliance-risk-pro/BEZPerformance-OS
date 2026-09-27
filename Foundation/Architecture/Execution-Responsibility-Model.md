---
id: ERM-001
title: Execution Responsibility Model
artifact_type: Subordinate architecture specification
version: "1.0"
status: Approved
approval_status: APPROVED
project_owner: Kate
project_owner_approval: APPROVED
approval_date: "2026-09-27"
implementation_authorized: false
runtime: NOT IMPLEMENTED
authority: SUBORDINATE TO ADR-0002
superior_decision: ADR-0002
related_adr: [ADR-0001, ADR-0002]
does_not_activate: [OBJ-003, OBJ-004, OBJ-005, OBJ-006, OBJ-007, OBJ-008, OBJ-009, OBJ-010, MVA-1, MVA-2, MVA-3]
---

# Execution Responsibility Model

**Status:** APPROVED v1.0

**Project Owner:** Kate

**Approval date:** 2026-09-27

**Implementation:** NOT AUTHORIZED

**Runtime:** NOT IMPLEMENTED

**Authority:** SUBORDINATE TO ADR-0002

**Project Owner approval:** APPROVED

Project Owner Kate approved this specification on 2026-09-27 as an active architecture specification subordinate to ADR-0002. This approval does not amend ADR-0002 and does not authorize implementation.

## 1. Place in the authority stack

```text
ADR-0002
    ↓
Execution Responsibility Model (this document)
    ↓
future implementation manifests
    ↓
future authorized MVA work
```

ADR-0002 remains the superior governing architecture decision. This specification explains responsibilities inside that decision. If this document and ADR-0002 disagree, ADR-0002 governs.

This specification does not override ADR-0001, ADR-0002, MPG-001, ESC-AWQ003-02, AWQ governance, Project Owner authority, or Human Gates.

It is not an ADR, an implementation manifest, an AWQ record, a runtime, a Harness implementation, an agent framework, a database schema, a Worker implementation, or a Sandbox implementation.

## 2. Design principle

**Capabilities, not vendors.**

No individual model, provider, IDE, cloud, agent SDK, framework, database, sandbox platform, or worker platform becomes constitutive to BEZPerformance through this specification. A named tool may appear only as a replaceable example.

The model remains valid if a current reasoning provider, Cursor, or GitHub disappears; if a later model is preferable; if a local model becomes preferable; or if execution infrastructure changes. Substitution replaces the example. It does not rewrite governance.

## 3. Canonical responsibility model

The responsibilities below are conditional. **Not every task traverses every responsibility.**

```text
PROJECT OWNER
        ↓
GOVERNANCE
        ↓
EXECUTION CONTROL ENVELOPE
        ↓
CAPABILITY CLASS
        ↓
OPTIONAL CAPABILITY PROFILE
        ↓
REASONING CAPABILITY          (only if reasoning is required)
        ↓
AUTHORIZED HANDS              (only if action is authorized)
        ↓
EXECUTION ACTOR
        ↓
EXECUTION ENVIRONMENT
        ↓
OPTIONAL SANDBOX BOUNDARY     (only if an isolation trigger applies)
        ↓
SESSION / EVENT HISTORY
        ↓
EVIDENCE
        ↓
VERIFIER
        ↓
OUTCOME
        ↓
BOUNDED LEARNING / REPLAN
```

A deterministic task traverses:

Governance → Control → Class A → local action → evidence → verification.

It uses no reasoning capability.

An architecture-reasoning task traverses:

Governance → Control → Class C → reasoning capability → evidence → verification → Human Gate if persistence or authority would change.

It uses no execution Hands unless a separate authorized item grants them.

## 4. Execution Control Envelope

**Execution Control Envelope**, working alias **Harness**, is a logical responsibility boundary. It is not currently a separate software component. It consolidates responsibilities already distributed across governed mechanisms. It does not create a second owner for any of them.

| Responsibility | Current governed owner |
|---|---|
| Task identity | AWQ item identity; agent-contract `task_id` / `run_id` / `attempt` |
| Authorization identity | AWQ `authority` and `authorization_locator`; Project Owner for material gates |
| Context boundary | Verifier and Architect contracts: manifest, identified artifact, and repository; Git wins if session memory disagrees (AWQ) |
| Capability policy | ADR-0002 §§3–4 |
| Routing policy | ADR-0002 §4, exercised by the Orchestrator (MPG-001 §15) |
| Authority envelope | ADR-0002 autonomy levels L0–L3 and the authorized AWQ item |
| Cost policy | ADR-0002 §4 principle. No cost ledger is implemented here |
| Retry ceilings | Orchestrator contract: `remediation_retry` maximum 2; `handoff_retry` maximum 1. ADR-0002 §§7–8 |
| Tool permissions | The authorized item and the role contract. Availability of a tool is not authorization |
| Evidence requirements | AWQ verification requirement; Verifier contract |
| Verifier invocation | AWQ transition ACTIVE → NEEDS_VERIFICATION; Verifier judges; Orchestrator does not self-pass |
| STOP conditions | STOP_DONE, STOP_GATE, STOP_BLOCKED, STOP_LOOP (run outcomes, not extra AWQ statuses) |
| Human Gates | ADR-0002 §14; Orchestrator and Builder contracts; ESC exclusions |
| Failover rules | ADR-0002 §9: same or already-authorized class; never a higher class |
| Traceability | Git history and AWQ evidence fields |

The envelope applies governance. It does not legislate, approve ADRs, or bypass a Project Owner gate.

## 5. Routing

Routing is a **policy inside the Execution Control Envelope**.

The Orchestrator is the current and only internal routing authority (MPG-001 §15). This specification does not create a Router component and does not redefine that role.

The Project Coordinator remains external supervisory coordination as already governed by MPG-001 §15. The Project Coordinator does not become a second internal router and is not redefined here.

A future Router component would change that authority boundary and would require a separate governed architecture decision. Until then, one internal routing authority remains.

Selecting a more capable reasoning profile does not grant tools, persistence, or publication. Those grants come only from the authorized task, the role, and the authority envelope.

## 6. Capability classes

Classes A–E are governed by ADR-0002 §3. This specification does not redefine them and does not add a class.

| Class | Meaning (ADR-0002, not restated as a new decision) |
|---|---|
| A | deterministic/local (hash, git, link check, exact transform) |
| B | lightweight reasoning (classification, small drafts) |
| C | high reasoning (architecture, contradiction analysis) |
| D | long-running / parallel / remote |
| E | structured persistent operational data |

Routing keys off the required class, not the brand. Class E remains gated by a future approved ADR and OBJ-010. Class D is used only when the authorized item names it.

## 7. Capability profiles

Capability classes A–E remain the stable routing taxonomy inherited from ADR-0002. This section does not redefine them.

A capability profile is an optional subordinate selector **inside** an already selected class. Profiles are not capability classes. They do not create authority, do not redefine a class, do not select tools, do not activate deferred objectives, and do not select or permanently bind a provider. They are not mandatory runtime machinery.

The names below are the current vocabulary of this specification. They are not a closed permanent registry. The vocabulary stays extensible as technology changes. Adding or replacing a profile does not require replacing this architecture merely because a reasoning capability evolves.

A future profile that would alter capability-class semantics, authority, assurance, Human Gates, security boundaries, or governance requires the corresponding governed architecture decision. A new name inside an existing class does not.

| Profile | Binding |
|---|---|
| `cheap_fast` | Class B |
| `general` | Class B only, and only for bounded light reasoning already inside the ADR-0002 meaning of Class B (classification, small drafts). It does not override the class. It is not permission to route open-ended or architecture-level work into Class B |
| `high_reasoning` | Class C |
| `specialist` | Flag on B or C. Not a class |
| `long_context` | Constraint on the class already selected. Not a class |
| `research` | Class C profile |

Architecture reasoning, high-complexity reasoning, or any work the authorized item already places in Class C remains Class C.

`research` profile is not authorization of OBJ-006, OBJ-007, or OBJ-008.

No Brain registry, provider registry, model-scoring database, automatic benchmark, or automatic provider switch is created.

## 8. Reasoning capability

**Reasoning capability**, working alias **Brain**, is a replaceable capability used only when reasoning is required.

A Brain is not governance, authority, execution permission, tool ownership, durable memory, Source of Truth, a specific provider, or a specific model.

- Brain ≠ provider
- Brain ≠ authority
- Brain ≠ Hands
- Brain ≠ governance
- Brain ≠ project memory

Class A may operate with no Brain.

## 9. Hands

**Hands** are authorized action capabilities.

Replaceable examples, not architecture dependencies: Terminal, Git, filesystem, scripts, Python, APIs, MCP/tools, browser, Cursor-mediated execution.

Reasoning authority does not imply execution authority. A reasoning capability receives Hands only when the authorized task, the role, and the authority envelope permit them.

## 10. Execution actor

Current execution actors are the Builder and authorized human-mediated execution.

The current execution environment is the local Mac. That is a present fact, not a permanent architecture requirement. Portability of the environment is stated in §12. This sentence does not authorize remote execution, a VM, a Worker, a Sandbox, a Cloud Agent, a container, or other infrastructure.

This specification does not call the current session a Worker and does not redefine Builder as Worker.

## 11. Worker boundary

Worker is a future abstraction only. No Worker is authorized by this specification. Worker is not required for MVA-1.

Conceptually, a future Worker would receive an authorized task, receive bounded permissions, execute inside an authority envelope, return result, evidence, and status, fail closed, and hold no independent governance authority.

Possible future variants: local, remote, ephemeral, persistent, scheduled, parallel.

Worker architecture would be considered only for unattended execution, scheduled execution, long-running jobs, parallel execution, remote execution, queue consumption, recoverable jobs, or a dedicated execution identity.

Worker ≠ Brain. Worker ≠ Execution Control Envelope.

## 12. Execution environment

The execution environment is where execution occurs.

Current execution environment: the local Mac. This is the present place of execution. It is not a permanent architecture requirement.

The governance model stays portable to a future compatible execution environment. Moving that place does not, by itself, replace the governance model. Naming the Mac does not authorize remote execution, a VM, a Worker, a Sandbox, a Cloud Agent, a container, or other infrastructure. Those remain separately governed and are not authorized here.

Execution environment ≠ Sandbox. The local Mac is not a governed Sandbox.

## 13. Sandbox boundary

A Sandbox is a deliberate isolation boundary. No Sandbox is authorized or implemented by this specification. A governed Sandbox runtime is not required for current MVA-1.

Dimensions a future boundary would have to be able to state: filesystem, network, credentials, secrets, processes, resources, persistence, cleanup, external access, and blast radius.

Possible future environments: process isolation, container, VM, remote isolated environment, provider-managed sandbox. A provider-managed sandbox would remain an example, not the universal boundary.

Sandbox architecture becomes relevant before untrusted code, autonomous code execution, privileged external access, secrets, destructive filesystem access, unknown dependencies, parallel autonomous workers, external untrusted inputs, or privileged APIs.

It is not required for reading the repository, a local deterministic transform, authorized Markdown edits, or architecture reasoning that does not execute.

## 14. Session, context, evidence, learning

| Term | Meaning |
|---|---|
| Governance | What is authorized and decided |
| Session / event history | What happened during an execution |
| Model context | Information supplied to a reasoning capability for one task |
| Evidence | Information sufficient to support verification of a claimed result |
| Learning signal | Verified information that may improve future operation inside an authorized envelope |

Invariants:

- Chat ≠ governance
- Session log ≠ governance
- Model context ≠ project memory
- A log ≠ automatically sufficient evidence
- A database ≠ governance Source of Truth
- Model memory ≠ governance Source of Truth

Git remains the governance Source of Truth unless a future governed decision explicitly changes that boundary. ADR-0002 does not make that change, and this specification does not either.

## 15. Minimum event and evidence identities

No schema and no database are defined. Future executions should be able to distinguish:

| Identity | Classification |
|---|---|
| Task identity | CURRENT DURABLE when recorded on an AWQ item or equivalent Git record |
| Run identity | CURRENT DURABLE when the authorized item or commit records it; otherwise CURRENT EPHEMERAL |
| Authorization identity | CURRENT DURABLE when the AWQ locator records it |
| Authority envelope | CURRENT DURABLE as the authorized item plus ADR-0002 levels |
| Input context | CURRENT EPHEMERAL (model/session). Durable only for the bytes the item persists in Git |
| Capability class | CURRENT DURABLE as architecture (ADR-0002). Per-item recording is future structured until an item requires it |
| Capability profile | Optional selector inside an existing class when an authorized item names one. Not durable machinery. Not a closed registry. Not mandatory runtime |
| Actions | CURRENT DURABLE when they are Git commits or files the item persists; otherwise CURRENT EPHEMERAL |
| Result | CURRENT DURABLE when committed or recorded on the AWQ outcome |
| Evidence | CURRENT DURABLE when the repository holds it. A pointer into a transient store is not, by itself, sufficient evidence |
| Verification | CURRENT DURABLE as the Verifier role and the AWQ verification gate. The report body is durable only when Git holds it |
| Outcome | CURRENT DURABLE as AWQ `outcome` / STOP name when the item records it |
| STOP reason | CURRENT DURABLE when recorded on the item; otherwise CURRENT EPHEMERAL |
| Cost observation | FUTURE STRUCTURED. The cost principle is already governed; the ledger is not |
| Learning signal | FUTURE STRUCTURED until a governed record persists a verified lesson |

## 16. Verification

Executor ≠ Verifier.

A reasoning capability is not Verifier authority.

Verifier ≠ Project Owner.

A successful execution is not a governance approval. A `verified` result does not approve architecture, ADRs, new authority, infrastructure, or a new capability class. COMPLETE remains the verifier-controlled AWQ outcome for an item, not ADR approval (ADR-0002 §2).

## 17. Autonomy and loops

The bounded conceptual loop remains the one ADR-0002 already approved as workflow, not runtime:

Observe → Generate → Prioritize → Route → Execute → Verify → Persist → Learn → Replan → Observe

Outcomes remain: PASS, FAIL, BLOCKED, HUMAN_GATE, RETRY, FALLBACK, COMPLETE, with the behaviors ADR-0002 §2 already states.

**This specification does not implement a loop engine.**

Any loop stays bounded by authorization, task scope, retry ceilings, capability class, evidence, the Verifier, STOP states, and Human Gates. Infinite loops are prohibited. Retry does not escalate authority. Execution failure does not escalate capability class.

## 18. Learning and authority

Auto-improvement may occur only inside an authorized envelope.

Auto-expansion of authority is prohibited.

Improvement areas that governance may later permit inside that envelope: routing heuristics, context assembly, execution practice, verification practice, failure recovery, cost efficiency, research quality, and evidence quality.

Better performance ≠ more authority. Any change to authority remains governed.

## 19. Cost and compute

**Minimum sufficient compute + maximum required assurance** (ADR-0002 §4, unchanged).

| Need | Selection |
|---|---|
| Deterministic | Class A, no reasoning capability |
| Small reasoning | B / `cheap_fast` |
| Bounded light reasoning already inside Class B | B / `general`. This profile does not override Class B and does not carry architecture or high-complexity work |
| Architecture or high complexity | C / `high_reasoning` |
| Specialized domain | B or C / `specialist` |
| Research reasoning | C / `research` (does not authorize OBJ-006/007/008) |
| Remote or long execution | Class D only when the item authorizes it |

Cost may reduce unnecessary compute. Cost may not reduce required evidence, verification, security, Human Gates, authority boundaries, or assurance. This specification creates no cost engine and no provider scoring.

## 20. Provider independence

```text
TASK REQUIREMENT
        ↓
CAPABILITY CLASS
        ↓
OPTIONAL CAPABILITY PROFILE
        ↓
COMPATIBLE REASONING CAPABILITY
        ↓
REQUIRED ASSURANCE
```

A new reasoning technology can be incorporated through the existing capability abstractions when it remains compatible with them. It does not require an architecture rewrite merely because it is cheaper, faster, longer-context, local, remote, multimodal, stronger at reasoning, or built with different implementation technology.

Architecture escalation is required only when the new capability would change a governed boundary: authority, capability-class semantics, security boundary, assurance requirement, execution responsibility, Source of Truth, Human Gate, or infrastructure architecture.

This specification does not build a Brain registry, a provider registry, a model-scoring database, automatic benchmarking, or automatic provider switching. Those remain future possibilities only if a later governed requirement justifies them. No provider name is adopted here.

## 21. Technology Intelligence boundary

Technology Intelligence remains future. Conceptual output, if later authorized:

Signal → Evidence → Assessment → Proposal.

Hard stop before adoption, implementation, and authority change.

It may eventually inform Learn and Replan. It may not become architecture authority.

This specification does not activate OBJ-006, OBJ-007, or OBJ-008 and does not implement Technology Intelligence.

## 22. Resilience

The responsibility model stays valid when a reasoning provider fails, changes price, or removes a capability; when GitHub or the internet is unavailable; when Cursor is unavailable; when a future Worker fails; when a future database fails; or when a superior model appears.

Fallback preserves the same or already-permitted capability class, the authority envelope, required assurance, and Human Gates. Failure does not automatically escalate privilege or capability class.

Local Git and the working copy continue for class A when a remote or a reasoning provider is unavailable. Publication waits. Recovery of governed documents remains a clone plus a Markdown reader. This specification does not claim an independent backup.

## 23. MVA-1 boundary

This specification does not authorize MVA-1. MVA-1 is not started.

A future MVA-1, only after a separate authorization, may formalize: task identity, authorization identity, capability class, local preflight, routing decision record, authority envelope, retry ceiling, STOP state, evidence requirement, and independent verification.

Capability profiles remain optional selectors inside classes A–E. They are not a closed registry and must not become mandatory MVA-1 runtime machinery unless a later authorization says so.

MVA-1 excludes: Workers; VM; containers; a governed Sandbox runtime; scheduler; Supabase; database runtime; Technology Intelligence runtime; automatic multi-provider switching; a Brain registry; a provider registry; model scoring; LangGraph; n8n; Claude Agent SDK; other agent SDKs; autonomous research loops; and OBJ-003–010 implementation.

## 24. Architecture invariants

1. Git is the governance Source of Truth.
2. Capability ≠ provider.
3. Reasoning ≠ authority.
4. Reasoning ≠ execution.
5. Execution ≠ governance.
6. Execution environment ≠ Sandbox.
7. Session history ≠ governance.
8. Model context ≠ durable project memory.
9. Logs ≠ automatically sufficient evidence.
10. Database ≠ governance Source of Truth.
11. Learning ≠ authority expansion.
12. Cost optimization ≠ assurance reduction.
13. Failure ≠ privilege escalation.
14. Worker ≠ Brain.
15. Worker ≠ Harness.
16. Verifier ≠ Project Owner.
17. A Human Gate cannot be bypassed by routing or fallback.
18. Tool availability ≠ authorization.
19. Provider availability ≠ architecture dependency.
20. Successful execution ≠ governance approval.

Invariants 6, 14, and 15 name distinctions this specification introduces. They do not amend ADR-0002. ADR-0002 already forbids treating providers as architecture and forbids implementing Workers in this decision.

## 25. Current, logical, and future classification

| Responsibility | Classification |
|---|---|
| Governance | CURRENT |
| Harness | LOGICAL ONLY |
| Routing | CURRENT as Orchestrator policy. LOGICAL ONLY as a separate component, which is not created |
| Capability classes | CURRENT (ADR-0002) |
| Capability profiles | LOGICAL ONLY as optional selectors inside A–E. Not a closed registry. Not runtime. Not a new class |
| Brain abstraction | LOGICAL ONLY |
| Hands | LOGICAL ONLY |
| Execution actor | CURRENT (Builder or authorized human) |
| Execution environment | CURRENT fact: local Mac. Not a permanent architecture requirement. Not a Sandbox |
| Worker | FUTURE and NOT AUTHORIZED |
| Sandbox | FUTURE and NOT AUTHORIZED |
| Session / event history | LOGICAL ONLY as a distinction. CURRENT EPHEMERAL as storage |
| Model context | LOGICAL ONLY. CURRENT EPHEMERAL |
| Evidence | CURRENT where Git holds it. LOGICAL ONLY as a layer |
| Verifier | CURRENT |
| Learning / Replan | CURRENT as an AWQ step inside authorized strategy. FUTURE as a structured learning store |
| Technology Intelligence | FUTURE and NOT AUTHORIZED |
| Database / runtime state | FUTURE and NOT AUTHORIZED |
| Scheduler | FUTURE and NOT AUTHORIZED |

## 26. No component proliferation

Do not add a component just because the component can exist.

Prefer an existing governed responsibility over a new component unless a future requirement proves the new component necessary.

- Harness = logical only.
- Router = no separate component.
- Brain = abstraction, not infrastructure.
- Hands = logical action capabilities.
- Worker = future.
- Sandbox = future.
- Session layer = logical only.
- Evidence layer = logical only.
- Database = future.
- Scheduler = future.
- Model registry = unnecessary currently.
- Provider registry = unnecessary currently.

## 27. What this approval does not do

Approval of this specification does not certify Foundation, activate Foundation Lock, resolve XDR-004, change OBJ status, modify agent contracts, or start MVA-1, MVA-2, or MVA-3. It does not authorize implementation.
