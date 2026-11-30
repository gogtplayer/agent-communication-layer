# Roadmap
0. Audit actual bridge, interfaces, credential separation, current telemetry and baseline. No production changes.
1. Walking skeleton: one task, one worker, immutable artifact, one completion event, deterministic validation and one reviewer; SQLite + Python + JSON Schema + local filesystem/Git.
2. Add leases, outbox, replay/deduplication, permissions, failure recovery; test crash and duplicate delivery.
3. Integrate one Hermes and one Herdr adapter, shadow mode; compare existing bridge versus gateway.
4. Add token accounting and quota guard; validate data provenance. Expand roles incrementally.
5. Add pull-context and optional local summarization; run paired benchmark.
6. Consider NATS JetStream, PostgreSQL, Temporal, MCP/A2A only when measured requirements justify them. No mandatory new infrastructure.
## Acceptance
No lost accepted state after restart; duplicate event does not repeat side effects; invalid schema/unauthorized access rejected; only approved transitions; artifacts traceable; zero model calls for L0; quality meets baseline; communication reduction measured. Production rollout needs owner approval, rollback to existing bridge, and low-risk pilot.
