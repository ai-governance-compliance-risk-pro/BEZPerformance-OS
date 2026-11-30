# Aktueller Projektstatus

**Sicht:** abgeleitet. Git bleibt maßgeblich.  
**Geprüft am:** 2026-11-30, vor Erstellung dieser Mappe.  
**Sprache:** Deutsch, nur für diese Führungssicht. XDR-004 bleibt offen.

## Geprüfter Repository-Stand (Verified repository baseline)

| Prüfung | Ergebnis |
|---|---|
| Pfad | `/Users/kateguzman/Desktop/PROYECTOS/BEZPerformance-OS` |
| Branch | `main`, gleichauf mit `origin/main` |
| Commit | `3a00dc22b7e2c6a5b44fc34247bd57d3d4ca7c55` |
| Betreff | `docs(architecture): approve ERM-001 v1.0` |
| Versionierte Dateien | 37 |
| Verfolgte Änderungen | keine |

Der kurze Name `3a00dc2` bezeichnet denselben Commit. Drei lokale, nicht versionierte Dateien liegen neben diesem Stand und gehören nicht zum Commit. Sie sind im [Projektbestand](Project-Inventory.md) genannt.

## Genehmigte Architektur (Approved architecture)

| Gegenstand | Status in der Quelle | Wirkung |
|---|---|---|
| MPG-001 | Active, genehmigt am 2026-09-14 | Operative Zielsetzung. Englisch ist nur für MPG-001 maßgeblich und löst XDR-004 nicht. |
| ADR-0001 | Approved, 2026-09-15 | Fünf Verantwortungsbereiche. Governance liegt quer dazu. |
| ADR-0002 | Approved, 2026-09-20 | Architektur der Ausführung. Umsetzung nicht autorisiert. |
| ERM-001 v1.0 | Approved, 2026-09-27, Kate | Untergeordnete Spezifikation zu ADR-0002. Umsetzung nicht autorisiert. |
| ESC-AWQ003-02 | APPROVED, 2026-09-16 | Verbindliches Planungsmodell: Roadmap und AWQ. |
| OBJ-001, OBJ-002 | `done` im Horizont `now` | Planungskette und veröffentlichte Agentenverträge. |

Das YAML-Feld `status` der Execution Roadmap bleibt `DRAFT`. Das ist der Dokumentstatus, nicht die Ablehnung des am 2026-09-16 genehmigten Betriebsmodells.

## Dokumentiertes, nicht zertifiziertes Wissen (Documented but uncertified knowledge)

Die Foundation enthält drei CKT-Kandidaten, ihre Quellenregister, Reviews, Audits und die Zertifizierungsunterlagen KPS-0002. Der Einstieg des Repositorys verzeichnet den Stand als wiederhergestellt und die Zertifizierung als offen.

Die Audits der Anspruch-Quellen-Prüfung bleiben `Blocked — Source Required`, weil die Gesprächsrunden und Anhänge nicht im Repository liegen. [VALIDATION.md](../../VALIDATION.md) bestätigt die Paketintegrität. Es zertifiziert das Wissen nicht und aktiviert Foundation Lock nicht.

Foundation Lock ist inaktiv.

## Zurückgestellte Ziele (Deferred objectives)

OBJ-003 bis OBJ-010 stehen in der Execution Roadmap auf `deferred`. Für jedes gilt `implementation_authorized: false` und ein Human Gate.

| Ziel | Gegenstand | Horizont |
|---|---|---|
| OBJ-003 | XDR-004 offen halten. Keine projektweite Sprachpolitik. | `later` |
| OBJ-004 | Zertifizierung der Foundation und Foundation Lock | `later` |
| OBJ-005 | Dokumentarische Hygiene. Der Zielstatus bleibt zurückgestellt. | `later` |
| OBJ-006 | Observatory | `later` |
| OBJ-007 | Continuous Intelligence | `later` |
| OBJ-008 | Technology & Knowledge Radar | `later` |
| OBJ-009 | GRC and Operational Intelligence | `later` |
| OBJ-010 | Datenbank, Laufzeit oder Scheduler | `later` |

Ein Horizont `next` ist nicht belegt. Diese Mappe füllt ihn nicht.

## Nicht autorisierte Umsetzung (Unauthorized implementation)

Nicht autorisiert sind:

- MVA-1, MVA-2 und MVA-3
- Zertifizierung der Foundation und Aktivierung von Foundation Lock
- Schließen von XDR-004 oder OBJ-003
- Umsetzung von OBJ-003 bis OBJ-010
- Observatory, Continuous Intelligence, Technology Radar, GRC-Engine
- Datenbank, Laufzeit oder Scheduler als operatives Gedächtnis
- Kommerzielle Produkte oder Leistungen
- Aufnahme der lokalen Pages-Datei, der AVERION-Unterlagen oder der historischen Codex-Kopie

## Offene Entscheidungen (Open decisions)

Diese Punkte sind offen. Diese Mappe entscheidet sie nicht.

1. **XDR-004.** Die Sprachfrage zwischen der strategischen Sprachregel und der technischen Arbeitssprache ist offen.
2. **XDR-001.** MPG-001 führt `xdr_001_status: Open`. ADR-0001 behandelt die Zuordnung als architektonisch entschieden. Eine Angleichung ist nicht Gegenstand dieses Auftrags.
3. **Verbleib des AI Tool Radar.** OBJ-008 bleibt zurückgestellt. Siehe [Vorschlag der nächsten Entscheidungen](Next-Horizon-Proposal.md).
4. **Ob eine Zertifizierung der Foundation eröffnet wird.** OBJ-004 bleibt zurückgestellt.
5. **Ob ein späterer Umfang für MVA-1 nur beschrieben werden darf.** Eine Beschreibung wäre eine eigene Autorisierung. Eine Umsetzung ist nicht erteilt.
6. **Verbleib der beiden lokalen PNG-Dateien.** Sie sind weder Quelle noch Teil dieses Auftrags. Eine korrigierte deutsche Fassung wäre ein eigener Auftrag.

Zurück zur [Führungsdokumentation](README.md).
