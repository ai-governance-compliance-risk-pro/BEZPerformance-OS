---
id: BP-Foundation-Certification-Workflow
project: BEZPerformance-OS
version: "1.0.0"
status: Prepared
created: "2026-09-10"
tags: [bezperformance-os, foundation, certification]
---

# Foundation Certification Workflow

Este procedimiento prepara la revisión de BP01, BP02 y BP03 bajo KPS-0002 v2.0. No certifica ningún CKT por anticipado. El orden de trabajo es BP01 → BP02 → BP03, seguido de una revisión transversal y la certificación final.

## Estado de ejecución

| Dominio | Charter | Foundation CKT KPS-0002 | Revisión | Certificación |
|---|---|---|---|---|
| BP01 — CORE / Master Strategy | Preparado | Candidate v1.0 recuperado | Revision Required | No certificado |
| BP02 — OS Architecture | Preparado | Candidate v1.0 recuperado | Revision Required | No certificado |
| BP03 — Universal Workspace | Preparado | Candidate v1.0 recuperado | Revision Required | No certificado |

El historial corregido indica que los CKTs antiguos corresponden a etapas anteriores. En esta tarea se recuperó la paginación accesible completa de BP01, BP02 y BP03, se inspeccionaron sus treinta adjuntos y se generaron tres candidatos bajo KPS-0002. Los charters se aplicaron desde esta tarea sin enviar mensajes a los chats originales. La revisión estructural pasó; las auditorías claim-to-source T7 existen y permanecen Blocked — Source Required porque los cuerpos de turnos y los binarios de adjuntos no están en este repositorio. ADR-0001 is Approved v1.0 (Kate, 2026-09-15); XDR-001 is resolved in design per Foundation-Knowledge-Matrix. La certificación continúa bloqueada por las auditorías T7 Blocked — Source Required (cuerpos de turnos y binarios de adjuntos no están en este repositorio). This workflow does not certify Foundation or activate Foundation Lock.

## 1. Generación e ingreso

1. Ejecutar el charter completo de BP01 en su conversación de origen, o con su historial exportado y adjuntos accesibles. Repetir después para BP02 y BP03.
2. Guardar cada resultado como Foundation/CKT/BP01/BP01-Foundation-CKT-v1.0.md, sustituyendo el dominio donde corresponda.
3. Registrar la versión del charter, fecha de ejecución, fuentes accesibles y lagunas. Mantener el estado Candidate / Uncertified.
4. Verificar que el archivo termina de forma completa, sin secciones truncadas, referencias a prompts ausentes ni contenido pendiente de ensamblar.
5. Conservar el original recibido y registrar las revisiones de candidatos en Git. Todavía no aplicar Foundation Lock.

Las rutas de CKT indicadas en este procedimiento ahora contienen los candidatos Foundation CKT v1.0 recuperados y siguen en estado Candidate / Uncertified. La carpeta Sources incluida en este paquete contiene evidencia de la construcción del estándar; no es el corpus de BP01, BP02 ni BP03.

## 2. Revisión individual

Completar estas cuatro revisiones para BP01, después BP02 y después BP03. Un fallo bloqueante requiere corrección del candidato afectado. Los dominios pueden alcanzar Review Passed individualmente, pero la certificación final espera la comparación de los tres. Así se evita certificar límites de conocimiento sin revisar los dominios vecinos.

| Revisión | Comprobación | Evidencia requerida | Criterio de salida |
|---|---|---|---|
| Structure Review | Metadatos, todas las secciones y siete extensiones | Tabla requisito → sección del CKT | Sin omisiones ni apartados vacíos sin explicación |
| Knowledge Review | Conceptos, razonamientos, alternativas, evolución y decisiones | Fuentes localizables y matriz fuente → contenido | Sin pérdida conocida de conocimiento material ni afirmaciones inventadas |
| Architecture Review | Scope, Out of Scope, Owns, Supports, References, Explicitly Does Not Own | Límites del charter y conceptos identificados | Sin apropiación de otros dominios; cruces pendientes registrados |
| Foundation Review | Reconstrucción, procedencia, estados y continuidad | Autoevaluación contrastada con el corpus | Candidato utilizable y limitaciones resueltas o explícitamente no materiales |

### Lista obligatoria de estructura

CKT Metadata; Strategic DNA; Chat Identity; First Principles; Executive Summary; Knowledge Base; Decision History; Evolution of Thinking; Rejected Concepts; Open Strategic Questions; Assets Created; Intellectual Contributions; Knowledge Boundaries; Current Status; Recommendations; Appendix A — Asset Registry; Appendix B — Strategic Terminology; Appendix C — Concept Relationships; Final Self-Review.

Además: Evidence Level; Knowledge Dependencies como sección; Decision Lifecycle y Strategic Weight en Decision History; Intellectual Traceability por concepto; Foundation Lineage en metadatos; Foundation Lock; Source Register / Source Gap Report.

En Decision History comprobar Context, Problem, Alternatives Considered, Decision, Reasoning, Impact y Maturity, además de los campos ampliados. Maturity admite Stable, Validated, Working y Hypothesis. No confundirla con aprobación, Evidence Level o Decision Lifecycle.

### Hallazgos y correcciones

- Blocking: fuente esencial ausente, contenido inventado, decisión falsamente aprobada, sección material omitida, corrupción o truncamiento, o conflicto de propiedad sin resolver.
- Major: razonamiento o trazabilidad material insuficiente. Impide certificar hasta su resolución.
- Minor: defecto editorial que no altera el conocimiento. Puede aceptarse con justificación explícita en el acta.

Cada hallazgo tendrá ID, severidad, requisito, localización en CKT, evidencia, corrección solicitada, responsable de dominio, estado y verificación. Volver a comprobar lo modificado y sus dependencias; reabrir la revisión transversal cuando una corrección afecte otro BP.

No rellenar vacíos de la fuente por inferencia. Si falta evidencia esencial, usar Blocked — Source Required e identificar la entrada concreta necesaria.

## 3. Foundation Knowledge Matrix y revisión transversal

Completar [Foundation Knowledge Matrix](Foundation-Knowledge-Matrix.md) a medida que se revisa cada candidato. Sus filas iniciales son límites derivados de los Chat Contexts; no acreditan existencia ni cobertura de conceptos en los CKTs.

Comprobar juntos los tres candidatos:

1. Cada concepto tiene propietario canónico o un conflicto explícito pendiente.
2. Referencias compartidas enlazan a IDs canónicos sin duplicar la definición como propia.
3. Estrategia de BP01, arquitectura de BP02 y operación de BP03 mantienen límites coherentes.
4. No hay decisiones contradictorias presentadas simultáneamente como vigentes.
5. Dependencias internas tienen destino válido y dependencias externas quedan identificadas como referencias.
6. Strategic DNA describe la contribución intelectual de cada BP; no se asigna la sección completa de todos los BP a BP01.
7. Un mismo producto o herramienta puede tener facetas distintas: diseño del repositorio en BP02 y uso cotidiano de GitHub en BP03, por ejemplo.

Si hay solapamiento, separar las facetas con su evidencia, registrar la resolución y volver a revisar los CKTs afectados. La revisión no autoriza inventar una nueva decisión de proyecto para reconciliar contradicciones históricas.

## 4. Acta de revisión y certificación

Crear un acta por candidato usando la siguiente plantilla. Los valores pendientes son campos de plantilla, no resultados. El acta debe identificar el contenido exacto revisado mediante ruta, versión y SHA-256.

```yaml
record_type: Foundation Certification
record_version: "1.0"
ckt_id: null
domain: null
ckt_path: null
ckt_version: "1.0"
ckt_sha256: null
standard_id: KPS-0002
standard_version: "2.0"
charter_version: "2.0.0"
reviewer: null
review_date: null
source_scope: null
structure_review: Pending
knowledge_review: Pending
architecture_review: Pending
foundation_review: Pending
cross_domain_review: Pending
certification_status: Pending
quality_score: null
quality_score_method: null
knowledge_coverage: Not verifiable
coverage_method: null
source_inventory_total: null
source_items_preserved: null
open_blocking_findings: null
open_major_findings: null
accepted_minor_findings: []
repository_ready: false
repository_approval: Pending
foundation_lock: Inactive
next_action: Receive candidate and source inventory
```

Debajo del bloque incluir:

| Hallazgo | Severidad | Requisito | CKT / fuente | Corrección | Estado | Verificación |
|---|---|---|---|---|---|---|

No asignar 10/10 ni 95–99% por formato o autoevaluación. Quality Score es opcional: si se usa, adjuntar rúbrica y resultados. Knowledge Coverage solo puede calcularse como elementos fuente preservados / elementos fuente relevantes inventariados × 100, con ambos inventarios y reglas de conteo. El dato describe el corpus inspeccionado, no garantiza recuperación de historia inaccesible. La cobertura numérica no sustituye la revisión cualitativa de razonamiento.

## 5. Decisión de certificación

Estados permitidos: Pending, Blocked — Source Required, Revision Required, Approved.

Approved exige las cuatro revisiones individuales y la transversal en Passed, identificación inequívoca del candidato, ausencia de hallazgos Blocking y Major abiertos, justificación de los Minor aceptados y acta atribuida a un revisor real. La autoevaluación del generador no constituye esa decisión.

Una revisión asistida por IA debe registrar qué agente o tarea la realizó y qué evidencia examinó; no inventar un comité ni firmas humanas. Si la aceptación de una decisión histórica no puede demostrarse, conservarla como propuesta o pregunta abierta. No promoverla para conseguir la certificación.

Tras el dictamen favorable, preparar el archivo final con estados Approved / Certified, review_status Passed y Foundation Lock activo; calcular su SHA-256 y cerrar el acta contra ese archivo exacto. El acta cerrada, y no un estado escrito por el generador, es la evidencia de certificación. A partir de entonces no modificar ese snapshot.

## 6. Repository Approval, GitHub y Obsidian

La certificación del conocimiento y la incorporación al repositorio son hitos distintos.

1. Preparar los tres CKTs certificados, actas, matriz completada y manifiesto de hashes.
2. Verificar enlaces relativos, YAML, nombres estables y ausencia de archivos temporales.
3. Identificar el repositorio y rama de destino y registrar Repository Approval según la autorización real del proyecto. Este paquete no inventa URL, rama, aprobación ni commit.
4. Incorporar los archivos mediante el flujo del repositorio autorizado. Registrar el commit o tag real en el acta de publicación o registro externo al snapshot.
5. Abrir la misma estructura Markdown en Obsidian. Los enlaces estándar relativos funcionan también en GitHub; no se requiere un plugin específico.
6. Mantener cada Foundation Asset certificado inmutable. Las evoluciones crean sucesores con nueva versión, Supersedes y Predecessor; el registro externo mantiene los vínculos hacia sucesores sin alterar el original.

## Prompt para iniciar una revisión

Ejecutar el siguiente texto con un candidato y su evidencia adjunta o accesible:

> Revisa el Foundation CKT adjunto bajo su Execution Charter KPS-0002 v2.0 y este Foundation Certification Workflow. Registra el dominio, versión, hash y fuentes realmente inspeccionadas. Completa Structure, Knowledge, Architecture y Foundation Review, con evidencia localizable y hallazgos accionables. Actualiza la Foundation Knowledge Matrix sin inventar contenido de los dominios aún no recibidos. Devuelve el acta y las correcciones requeridas. Mantén la certificación pendiente hasta completar la revisión transversal de BP01, BP02 y BP03. Si falta evidencia material, identifica exactamente qué falta y marca el resultado Blocked — Source Required. No declares publicación, aprobación humana ni certificación sin el registro correspondiente.

## Procedencia y decisiones editoriales

Base histórica: mensaje fbb6ea93-c3bb-4808-8db2-0e2fffe1d62c de la conversación 6a628981-5884-83eb-aec9-430399f74eb5: cinco revisiones, Foundation Knowledge Matrix y certificación antes de incorporar al repositorio.

Extensiones aprobadas en el historial: mensaje b89ece37-12c3-4fe2-a2e7-080465235c1b. Corrección de ejecución: mensaje 65886458-fdbb-476d-aabd-348249cfa0f0.

Concreciones editoriales de esta entrega: estados operativos, severidades, hashes, plantillas, criterio de cobertura y certificación final después de revisar conjuntamente los tres candidatos. No se presentan como decisiones históricas ya tomadas.
