# Vorschlag für die nächsten Entscheidungen

**Status dieses Dokuments:** Vorschlag.  
**Nicht:** ein genehmigter Ausführungshorizont (Explicitly not an approved execution horizon), ein Ersatz der Execution Roadmap oder eine Autorisierung zur Umsetzung.

Die offenen Entscheidungen betreffen die Zuordnung des Radars, die Zertifizierung der Foundation und einen möglichen Umfang von MVA-1 (Open decisions concerning radar disposition, Foundation certification and potential MVA-1 scope). Fristen und Fertigstellungsgrade werden nicht behauptet (No unsupported timelines or completion percentages).

Die Execution Roadmap verwendet die Horizonte `now`, `next` und `later`. Belegt ist `now` für OBJ-001 und OBJ-002. Ein Eintrag `next` ist nicht vorhanden, weil über die bereits abgeschlossene Planungskette hinaus keine weitere Umsetzung autorisiert ist. OBJ-003 bis OBJ-010 bleiben `later` und `deferred`.

Dieses Dokument führt keine Phase 1, Phase 2 oder eine andere Phasennummer ein. Es nennt keine Wochen, Meilensteine oder Fertigstellungsgrade.

## Offene Entscheidung 1 — Verbleib des AI Tool Radar

**Frage:** Bleibt die lokale Pages-Datei außerhalb des Repositorys, wird sie einem anderen Bestand zugeordnet, oder gibt es später einen eigenen, eng begrenzten Prüfauftrag?

**Human Gate:** erforderlich, bevor eine Datei aufgenommen, verschoben oder inhaltlich ausgewertet wird.

**Unverändert bis dahin:** OBJ-008 bleibt zurückgestellt und `implementation_authorized: false`. Die Pages-Datei und die externen AVERION-Fassungen werden nicht eingebracht. Es wird kein Radar-Betrieb eingerichtet.

## Offene Entscheidung 2 — Zertifizierung der Foundation

**Frage:** Soll das vorhandene Zertifizierungsverfahren für die drei CKT-Kandidaten eröffnet werden?

**Human Gate:** erforderlich. Die Audits bleiben `Blocked — Source Required`, solange die maßgeblichen Gesprächsquellen nicht im Repository verfügbar sind.

**Unverändert bis dahin:** OBJ-004 bleibt zurückgestellt. Die Foundation gilt nicht als zertifiziert. Foundation Lock bleibt inaktiv. Diese Mappe stellt keinen Zertifizierungsantrag.

## Offene Entscheidung 3 — Möglicher Umfang von MVA-1

**Frage:** Soll später, in einem eigenen Auftrag, nur der Umfang von MVA-1 beschrieben werden?

**Human Gate:** erforderlich, und zwar bevor eine solche Beschreibung beginnt. Die Beschreibung wäre keine Umsetzung. Auch sie ist heute nicht autorisiert.

**Unverändert bis dahin:** MVA-1, MVA-2 und MVA-3 bleiben nicht autorisiert. ADR-0002 und ERM-001 bleiben Architektur ohne Umsetzung. Es entsteht kein Laufzeitdienst, kein Worker, keine Sandbox und kein kommerzielles Angebot.

## Erforderliche Human Gates (Required Human Gates)

| Entscheidung | Gate vor dem ersten Schreibvorgang | Was das Gate nicht erteilt |
|---|---|---|
| Radar | Ja | OBJ-008, Aufnahme von Pages oder AVERION |
| Foundation-Zertifizierung | Ja | Zertifikat, Foundation Lock |
| MVA-1-Umfang | Ja | Umsetzung von MVA-1 |
| Commit dieser Führungssicht | Ja, gesonderte Freigabe | Push oder Veröffentlichung |

## Keine Umsetzungsautorisierung (No implementation authorization)

Dieser Vorschlag autorisiert keine Umsetzung, keine Aktivierung zurückgestellter Ziele und keine Änderung von MPG-001, ADR-0001, ADR-0002 oder ERM-001.

Die nächste zulässige Handlung nach unabhängiger Prüfung ist die menschliche Entscheidung über einen Commit. Ein Push ist davon getrennt und ebenfalls nicht erteilt.

Zurück zur [Führungsdokumentation](README.md).
