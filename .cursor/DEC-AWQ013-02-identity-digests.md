# DEC-AWQ013-02 identity-digest record

This file is the durable `DEC-AWQ013-02` identity-digest record authorized by Project Owner (Kate) GATE-5 approval.

This file is the explicit human request reserved by `orchestrator.md` lines that forbade a run-log absent a human request.

Schema is exactly these seven fields only: `task_id`, `run_id`, `attempt`, `manifest_version`, `requirement_manifest_hash`, `artifact_sha256`, overall status. Append-only. Do not persist criterion text, evidence, or narrative.

Owner: Orchestrator (router of the audit trail). Retention: keep all rows; do not rewrite history.

Start with an empty data table (header only). This implementation does not invent past run verdicts.

Provenance: AWQ-013 v2 GATE-5 option 3; GATE-2 not authorized; MPG-001 byte-unchanged.

| task_id | run_id | attempt | manifest_version | requirement_manifest_hash | artifact_sha256 | overall status |
|---|---|---|---|---|---|---|
