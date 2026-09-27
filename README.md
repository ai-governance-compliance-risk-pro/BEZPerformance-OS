---
project: BEZPerformance-OS
package_version: "1.1.0"
created: "2026-09-10"
status: Three CKT candidates recovered — certification pending
---

# BEZPerformance-OS — Foundation Certification

This package now contains three self-contained KPS-0002 Execution Charters and three Foundation CKT v1.0 candidates reconstructed directly from the accessible BP01, BP02 and BP03 conversations.

## Strategic Direction and Project Goal

- [Master Project Goal (MPG-001 v1.0)](BEZPerformance-OS-Master-Project-Goal-v1.0.md) — Status: Active (effective 2026-09-14, approved by Kate).
- **Authority model**: BP01 maintains foundational strategic authority. MPG-001 acts as the active operational strategic synthesis translating recovered strategic direction into operational execution without modifying the uncertified status of Foundation artifacts.
- **Human interface and Obsidian vault**: The repository root serves directly as the root/vault for Obsidian. Human navigation and knowledge browsing occur via Obsidian's native file explorer and search without requiring plugins, custom configurations, or duplication of content. Standard portable Markdown links (`[label](path)`) ensure full compatibility across GitHub, Cursor, and Obsidian.

## Execution Charters

| Domain | Canonical charter |
|---|---|
| BP01 — CORE / Master Strategy | [KPS-0002-BP01-Foundation-Certification.md](Foundation/Standards/KPS/KPS-0002-BP01-Foundation-Certification.md) |
| BP02 — OS Architecture | [KPS-0002-BP02-Foundation-Certification.md](Foundation/Standards/KPS/KPS-0002-BP02-Foundation-Certification.md) |
| BP03 — Universal Workspace | [KPS-0002-BP03-Foundation-Certification.md](Foundation/Standards/KPS/KPS-0002-BP03-Foundation-Certification.md) |

## Recovered CKT candidates

| Domain | Candidate | Source register | Status |
|---|---|---|---|
| BP01 | [BP01 Foundation CKT v1.0](Foundation/CKT/BP01/BP01-Foundation-CKT-v1.0.md) | [BP01 Source Register](Foundation/CKT/BP01/BP01-Source-Register.md) | Candidate / Uncertified |
| BP02 | [BP02 Foundation CKT v1.0](Foundation/CKT/BP02/BP02-Foundation-CKT-v1.0.md) | [BP02 Source Register](Foundation/CKT/BP02/BP02-Source-Register.md) | Candidate / Uncertified |
| BP03 | [BP03 Foundation CKT v1.0](Foundation/CKT/BP03/BP03-Foundation-CKT-v1.0.md) | [BP03 Source Register](Foundation/CKT/BP03/BP03-Source-Register.md) | Candidate / Uncertified |

Accessible pagination is complete for all three conversations. Thirty attachments were visually inspected. The registers distinguish the corpus actually examined from facts that would require current external verification.

## Review and certification

Follow the [Foundation Certification Workflow](Foundation/Reviews/Foundation-Certification-Workflow.md) and the populated [Foundation Knowledge Matrix](Foundation/Reviews/Foundation-Knowledge-Matrix.md).

Initial cross-domain review found one Major issue: BP01’s historical Operating Map and BP02’s later layer proposals need a canonical mapping decision. [ADR-0001 — Canonical Architecture Mapping](Foundation/Architecture/ADR-0001-Canonical-Architecture-Mapping.md) now provides a concrete proposed resolution. The T7 claim-to-source audits exist and remain Blocked — Source Required because turn bodies and attachment binaries are not in this repository. Certification remains pending. ADR-0001 is Approved v1.0 (XDR-001 resolved in design). [ADR-0002 — Hybrid Autonomous Execution & Resilience Architecture](Foundation/Architecture/ADR-0002-Hybrid-Autonomous-Execution-Resilience-Architecture.md) is Approved v1.0 as architecture only (Kate, 2026-09-20); it does not authorize MVA-1/2/3 implementation, Foundation certification, or Foundation Lock. Foundation Lock is inactive. [Execution Responsibility Model](Foundation/Architecture/Execution-Responsibility-Model.md) (ERM-001) is Approved v1.0 (Kate, 2026-09-27), subordinate to ADR-0002, and does not authorize implementation.

| Domain | Review record | Claim-to-source audit |
|---|---|---|
| BP01 | [BP01 Foundation Review](Foundation/Reviews/BP01-Foundation-Review-v1.0.md) | [BP01 Claim-Source Audit](Foundation/Reviews/BP01-Claim-Source-Audit-v1.0.md) |
| BP02 | [BP02 Foundation Review](Foundation/Reviews/BP02-Foundation-Review-v1.0.md) | [BP02 Claim-Source Audit](Foundation/Reviews/BP02-Claim-Source-Audit-v1.0.md) |
| BP03 | [BP03 Foundation Review](Foundation/Reviews/BP03-Foundation-Review-v1.0.md) | [BP03 Claim-Source Audit](Foundation/Reviews/BP03-Claim-Source-Audit-v1.0.md) |

## Versions and provenance

- Historical standard: KPS-0002 v2.0, recorded as frozen in BP02.
- Charter packaging: 2.0.0.
- CKT candidates: 1.0.
- Source chats: BP01 `6a4e52fb-c97c-83eb-8028-044693909acc`; BP02 `6a628981-5884-83eb-aec9-430399f74eb5`; BP03 `6a6656b8-71dc-83ed-a2f2-7f8c792261bf`.
- [Recovered master prompt](Foundation/Standards/KPS/Sources/KPS-0002-Master-Prompt-v2.0-Source.md).
- [Recovered extension review](Foundation/Standards/KPS/Sources/KPS-0002-Approved-Extensions-Source.md).
- [Validation record](VALIDATION.md).

No GitHub publication, repository approval, human certification or immutable Foundation lock is claimed.
