# Projekt- und Dokumentenbestand

**Sicht:** abgeleitet. Eine Datei in dieser Liste wird dadurch nicht zur Autorität.  
**Basiscommit:** `3a00dc22b7e2c6a5b44fc34247bd57d3d4ca7c55`  
**Zählung:** 37 versionierte Pfade, gelesen mit `git ls-tree -r --name-only HEAD`.

## Bestand der 37 Dateien im Basiscommit (Inventory of the 37 files at the baseline commit)

Alle folgenden Pfade sind in Git versioniert. Empfohlene Verfügung: unverändert im Repository belassen. Dieser Auftrag verschiebt und löscht sie nicht.

### Einstieg und Integrität

| Pfad | Rolle |
|---|---|
| `README.md` | Einstieg. Zertifizierung ausstehend. |
| `VALIDATION.md` | Integrität des Foundation-Pakets, nicht Wissenserklärung. |
| `BEZPerformance-OS-Master-Project-Goal-v1.0.md` | MPG-001, Active. |
| `.gitignore` | Schließt `.DS_Store` und `.obsidian/` aus. |

### Foundation

| Pfad |
|---|
| `Foundation/.gitkeep` |
| `Foundation/Architecture/ADR-0001-Canonical-Architecture-Mapping.md` |
| `Foundation/Architecture/ADR-0002-Hybrid-Autonomous-Execution-Resilience-Architecture.md` |
| `Foundation/Architecture/Execution-Responsibility-Model.md` |
| `Foundation/CKT/BP01/BP01-Foundation-CKT-v1.0.md` |
| `Foundation/CKT/BP01/BP01-Source-Register.md` |
| `Foundation/CKT/BP02/BP02-Foundation-CKT-v1.0.md` |
| `Foundation/CKT/BP02/BP02-Source-Register.md` |
| `Foundation/CKT/BP03/BP03-Foundation-CKT-v1.0.md` |
| `Foundation/CKT/BP03/BP03-Source-Register.md` |
| `Foundation/Reviews/BP01-Claim-Source-Audit-v1.0.md` |
| `Foundation/Reviews/BP01-Foundation-Review-v1.0.md` |
| `Foundation/Reviews/BP02-Claim-Source-Audit-v1.0.md` |
| `Foundation/Reviews/BP02-Foundation-Review-v1.0.md` |
| `Foundation/Reviews/BP03-Claim-Source-Audit-v1.0.md` |
| `Foundation/Reviews/BP03-Foundation-Review-v1.0.md` |
| `Foundation/Reviews/Foundation-Certification-Workflow.md` |
| `Foundation/Reviews/Foundation-Knowledge-Matrix.md` |
| `Foundation/Standards/KPS/KPS-0002-BP01-Foundation-Certification.md` |
| `Foundation/Standards/KPS/KPS-0002-BP02-Foundation-Certification.md` |
| `Foundation/Standards/KPS/KPS-0002-BP03-Foundation-Certification.md` |
| `Foundation/Standards/KPS/Sources/KPS-0002-Approved-Extensions-Source.md` |
| `Foundation/Standards/KPS/Sources/KPS-0002-Master-Prompt-v2.0-Source.md` |

### Operations, Platform, Knowledge-Domains, Agents

| Pfad | Rolle |
|---|---|
| `Operations/AWQ/Autonomous-Work-Queue-Master.md` | Dauerhafter Arbeitsstatus. |
| `Operations/Roadmaps/Execution-Roadmap-v1.0.md` | Planungshorizonte. |
| `Platform/.gitkeep` | Platzhalter, kein Spezifikationsdokument. |
| `Knowledge-Domains/.gitkeep` | Platzhalter, kein lebendes Wissensdokument. |
| `Agents/.gitkeep` | Platzhalter. Die veröffentlichten Agentenverträge liegen unter `.cursor/agents/`. |

### Cursor-Verträge

| Pfad |
|---|
| `.cursor/DEC-AWQ013-02-identity-digests.md` |
| `.cursor/agents/architect.md` |
| `.cursor/agents/builder.md` |
| `.cursor/agents/orchestrator.md` |
| `.cursor/agents/verifier.md` |

Die Verträge unter `.cursor/agents/` sind versionierte Arbeitsregeln. Sie sind nicht die leeren Ordner unter `Agents/`. Eine Verlegung ist nicht entschieden und wird hier nicht vorgenommen.

## Lokale, nicht versionierte Materialien (Local untracked materials)

Diese drei Dateien liegen im Arbeitsverzeichnis und sind nicht Teil von `3a00dc2`.

| Datei | Datum der Änderung | Versionierung | Empfohlene Verfügung |
|---|---|---|---|
| `AI_Tool_Radar_2026_Gesamtuebersicht_DE.pages` | 2026-10-14 | nicht versioniert | Nicht aufnehmen. Die Zuordnung ist eine offene menschliche Entscheidung. OBJ-008 bleibt zurückgestellt. |
| `BEZPerformance-OS_ Phase 1 abgeschlossen-1.png` | 2026-11-21 | nicht versioniert | Nicht verschieben und nicht ersetzen. Keine Autorität. Eine korrigierte deutsche Fassung braucht einen eigenen Auftrag. |
| `BEZPerformance-OS_ Roadmap zur strategischen Aktivierung-2.png` | 2026-11-21 | nicht versioniert | Ebenso. Keine Fristen und keine Zertifizierung aus diesem Bild übernehmen. |

`.obsidian/` und `.DS_Store` sind durch `.gitignore` ausgeschlossen. Sie sind keine Projektquelle.

## Historische und externe Materialien (Historical and external materials)

### Historische Codex-Kopie

Pfad, nur als Nachweis des Ortes: `/Users/kateguzman/Documents/Codex/2026-09-10/referenced-chatgpt-conversation-this-is-an-2/outputs/BEZPerformance-OS`

Am 2026-11-30 enthält dieser Ordner 19 Dateien und kein `.git`. Sichtbar sind README, VALIDATION und ein älterer Foundation-Bestand einschließlich ADR-0001. Nicht vorhanden sind MPG-001, ADR-0002, ERM-001 und `Operations/`.

Empfohlene Verfügung: als historische Kopie außerhalb belassen. Nicht in das Repository kopieren und nicht zur Berichtigung des aktuellen Standes verwenden.

### Externe AVERION-Unterlagen

Pfad, nur als Nachweis des Ortes: `/Users/kateguzman/Desktop/PROYECTOS/AVERION`

Für die offene Radarfrage sind dort eigenständige Dateien erkennbar, darunter `AI_Tool_Radar_AVERION_v1.0.docx`, `AI_Tool_Radar_2026_Gesamtuebersicht_DE.docx`, `AI_Tool_Radar_2026_Gesamtuebersicht_DE_v2.docx` und `v1. AI_Tool_Radar_2026_Gesamtuebersicht_DE_FINAL.pdf`.

Der Ordner enthält weitere geschäftliche Unterlagen. Sie wurden nicht gelesen und werden hier nicht verzeichnet.

Empfohlene Verfügung: nichts in BEZPerformance-OS übernehmen, bis eine menschliche Entscheidung die Radarfrage schließt. OBJ-008 bleibt zurückgestellt. Es wird kein Produkt und keine Leistung genehmigt.

## Versionierungsstatus (Versioning status)

| Klasse | Stand |
|---|---|
| Versioniert in `3a00dc2` | die 37 Pfade oben |
| In diesem Auftrag neu, noch nicht committet | die vier Dateien unter `Operations/Executive/` und die Ergänzung von AWQ-017 |
| Lokal, unversioniert | eine Pages-Datei und zwei PNG-Dateien |
| Ignoriert | `.obsidian/`, `.DS_Store` |
| Außerhalb des Repositorys | Codex-Kopie und AVERION-Ordner |

## Empfohlene Verfügung (Recommended disposition)

1. Die 37 Dateien des Basiscommits bleiben die kanonische Menge, bis ein eigener Auftrag etwas daran ändert.
2. Die Führungstexte bleiben eine abgeleitete Sicht und werden nur nach gesonderter Freigabe committet.
3. Pages, PNG, AVERION und Codex bleiben draußen.
4. Keine Datei dieser Liste wird dadurch zum Zertifikat oder zum Ausführungsauftrag.

## Nachweis und Autorität (Explicit distinction between evidence and authority)

| Art | Was sie tragen darf | Was sie nicht ist |
|---|---|---|
| Git-Commit `3a00dc2` | Maßgeblicher Text der versionierten Dateien | Keine Zertifizierung der Foundation |
| MPG-001, ADR-0001, ADR-0002, ERM-001 | Genehmigte Autorität in ihrem jeweiligen Rang | Keine Umsetzungserlaubnis für MVA-1 |
| Execution Roadmap und AWQ | Planung und Arbeitsstatus | Kein Ersatz für eine menschliche Freigabe gesperrter Ziele |
| VALIDATION.md | Integrität der dort geführten Hashes | Keine Wissenserklärung |
| Diese Führungssicht | Lesbare Ableitung | Keine Quelle der Wahrheit |
| Lokale PNG- und Pages-Dateien | Hinweis, dass Material existiert | Keine Autorität und kein genehmigter Plan |
| Codex-Kopie | Historischer Nachweis eines älteren Pakets | Kein aktueller Stand |
| AVERION-Dateien | Externes Material einer offenen Zuordnungsfrage | Keine Quelle für BEZPerformance-OS |

Zurück zur [Führungsdokumentation](README.md).
