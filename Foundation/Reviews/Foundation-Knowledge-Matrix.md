---
id: Foundation-Knowledge-Matrix
version: "0.2.0"
status: Populated — certification pending
created: "2026-09-10"
tags: [bezperformance-os, foundation, knowledge-matrix]
---

# Foundation Knowledge Matrix

Cross-domain ownership map derived from the three recovered KPS-0002 candidates. “Provisional” means the mapping passed an initial boundary review but is not locked by a certification act.

| ID | Concept / facet | Canonical owner | Canonical CKT ID | Referenced by | Evidence | Status |
|---|---|---|---|---|---|---|
| FKM-001 | Purpose, positioning and value proposition | BP01 | BP01-C01 | BP02, BP03 | BP01 source and CKT | Provisional |
| FKM-002 | Six foundational beliefs | BP01 | BP01-P01–P06 | BP02, BP03 | Frozen-belief source turn | Provisional |
| FKM-003 | Interior-design-inspired Method | BP01 | BP01-C02 | BP02 | User-originated concept and approvals | Provisional |
| FKM-004 | BEZPerformance / AVERION boundary | BP01 | BP01-C08 | BP02 | BP01 decision history | Provisional |
| FKM-005 | Organizational Intelligence and Capability Design | BP01 | BP01-C05–C06 | BP02 | BP01 source; final approval partly open | Provisional |
| FKM-006 | The Observatory as strategic capability | BP01 | BP01-C12 | BP02 | BP01 source; architecture placement open | Provisional |
| FKM-007 | Knowledge Operating System architecture | BP02 | BP02-C01 | BP01, BP03 | Earlier CKT and BP02 history | Provisional |
| FKM-008 | Semantic and repository architecture | BP02 | BP02-C02–C04 | BP01, BP03 | BP02 decisions and screenshots | Provisional |
| FKM-009 | Knowledge Domains and lifecycle | BP02 | BP02-C05 | BP01 | BP02 CKT and screenshots | Provisional |
| FKM-010 | Agent / knowledge responsibility boundary | BP02 | BP02-C06 | BP03 | BP02 architecture | Provisional |
| FKM-011 | Knowledge governance and MAR | BP02 | BP02-C07 | BP01, BP03 | BP02 decisions | Provisional |
| FKM-012 | CKT, KPS, BDS and certification mechanics | BP02 | BP02-C08–C12 | All BPs | BP02 source | Provisional |
| FKM-013 | Universal Workspace | BP03 | BP03-C01 | BP02 | BP03 source and prior CKT | Provisional |
| FKM-014 | Context Continuity | BP03 | BP03-C02 | BP02 | BP03 source | Provisional |
| FKM-015 | Device Responsibility Model | BP03 | BP03-C03 | BP02 | BP03 source | Provisional |
| FKM-016 | Mission Control and Mobile Operator | BP03 | BP03-C04, BP03-C07 | BP02 | BP03 source | Provisional |
| FKM-017 | GitHub workflow as daily synchronization | BP03 | BP03-C05 | BP02 | BP03 source and screenshots | Provisional |
| FKM-018 | GitHub as architectural authority/history | BP02 | BP02-C03 | BP03 | BP02 source | Provisional |
| FKM-019 | Strategic DNA of each domain | Each BP owns its domain contribution | Strategic DNA sections | Other BPs by reference | Three CKTs | Provisional |

## Facet resolution

| Shared term | BP01 facet | BP02 facet | BP03 facet |
|---|---|---|---|
| Foundation | Defines strategic meaning and beliefs | Defines storage, lifecycle and governance | References it as a constraint |
| Operating System | Defines business meaning and intellectual purpose | Owns system architecture | Owns operational experience |
| GitHub | References a home for assets | Owns authority, versioning and repository architecture | Owns daily synchronization workflow |
| Obsidian | References knowledge usage | Owns relationship to canonical repository | Owns knowledge-work experience |
| Agents | Sets strategic constraints | Owns structural placement and knowledge boundary | Owns delegated operational workflow |
| Method | Owns company method and client reasoning | Owns documentation/architecture methods | Applies method through workflows |
| Governance | Owns business principles | Owns system governance mechanisms | Applies human approval operationally |

## Relationships

| ID | Origin | Relationship | Destination | Evidence | Conflict | Resolution | Status |
|---|---|---|---|---|---|---|---|
| REL-001 | BP01 Foundation | Constrains | BP02 architecture | BP01/BP02 CKTs | None | Reference BP01; do not duplicate strategy | Provisional |
| REL-002 | BP02 architecture | Enables | BP03 Universal Workspace | BP02/BP03 CKTs | None | BP03 supplies operating requirements | Provisional |
| REL-003 | BP03 findings | Handoff to | BP02 decisions | BP03 Constitution | Possible layer ownership | BP02 decides architecture; BP03 retains experience | Provisional |
| REL-004 | BP01 Observatory | Requires placement by | BP02 | BP01 open question | Ownership ambiguity | BP01 owns strategic purpose; BP02 owns structural placement | Open minor |
| REL-005 | BP03 GitHub workflow | Uses | BP02 source-of-truth architecture | Both CKTs | Terminology overlap | Separate workflow from authority | Resolved |
| REL-006 | BP01 Operating Map | Maps to | BP02 repository architecture | Both CKTs; ADR-0001 | Multiple taxonomies | BP01 owns the strategic view; BP02 owns repository structure | Resolved |

## Cross-domain findings

| Finding | Severity | Description | Required action | Status |
|---|---|---|---|---|
| XDR-001 | Major | BP01 Operating Map and BP02 layer proposals use different taxonomies without a recorded canonical supersession | Review and approve Foundation/Architecture/ADR-0001-Canonical-Architecture-Mapping.md | Resolved |
| XDR-002 | Minor | “Digital Operating System” and “AI Knowledge Operating System” appear as overlapping parent labels | Establish one canonical system name and treat the other as historical or scoped vocabulary | Open |
| XDR-003 | Minor | Governance appears as BP01 strategic principles, BP02 transverse system control and BP03 human approval | Retain facet split in canonical definitions | Resolved provisionally |
| XDR-004 | Minor | BP01 German-master rule differs from BP02’s later English-official proposal | BP01 owns company language policy; record a deliberate cross-domain language decision before publication | Open |
| XDR-005 | Minor | Tool roles may have changed since the historical chats | Revalidate current capabilities during implementation without rewriting historical CKTs | Open |

## Certification gate

- BP01 source recovered: complete accessible pagination; 113 turns; 10 attachments inspected.
- BP02 source recovered: complete accessible pagination; 161 turns; 10 attachments inspected.
- BP03 source recovered: complete accessible pagination; 36 turns; 10 attachments inspected.
- Three KPS-0002 candidates created: yes.
- Structure review: Passed in the BP01, BP02 and BP03 Foundation Review records. VALIDATION.md already records required CKT headings, candidate states and inactive locks as verified. This line does not recertify FKM rows, close XDR-001, or change certification or Foundation Lock status.
- Knowledge review: T7 claim-to-source audit executed (Builder); recommendation Blocked — Source Required for BP01, BP02 and BP03. See Foundation/Reviews/BP01-Claim-Source-Audit-v1.0.md, BP02-Claim-Source-Audit-v1.0.md and BP03-Claim-Source-Audit-v1.0.md. FKM-001–019, REL-001–006 and XDR-* rows are not recertified. XDR-001 resolved in design via approved ADR-0001.
- Architecture review: resolved in design via approved ADR-0001 (XDR-001 resolved).
- Foundation certification: Pending.
- Foundation Lock: Inactive for all candidates.
