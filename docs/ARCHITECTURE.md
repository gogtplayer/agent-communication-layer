# Architecture
Proposed, not verified.
```mermaid
flowchart TD
 O[Orchestrator] --> G[Deterministic Gateway]
 G --> D[(SQLite task state + outbox)]
 G --> H[Hermes role adapters]
 G --> W[Herdr worker adapters]
 H --> A[Artifact store / Git]
 W --> A
 G --> L[Local summarizer, optional]
```
Central orchestrator owns policy and exceptions, not every status update. Gateway validates messages, enforces permissions, deduplicates and dispatches approved transitions. Workers pull context and write artifacts directly. Git stores versioned code/specs, local filesystem stores large logs, SQLite WAL stores operational state (single-host only; not a network filesystem). Existing bridge with atomic rename/ledger should be evaluated as transport before creating a replacement.
## State machine
queued → claimed → running → review_pending → accepted; blocked, failed and canceled are explicit states. A worker completion is not acceptance. Use transactional claim with lease and fencing token, heartbeat without LLM, bounded retries, stable idempotency key, transactional outbox and at-least-once delivery. Deduplicate consumer side effects; do not promise exactly-once execution. Preserve audit trail and artifact checksum/commit. Crash recovery must reconcile leases, artifacts and external side effects.
## Interfaces
CLI first: claim, read-task, heartbeat, emit, attach, complete, fail, review. Adapters map actual supported interfaces only; do not assume terminal injection or session APIs. Git worktree per coding task; reviewer gets immutable commit and test evidence. Secrets stay outside artifacts; restrict path traversal, untrusted content, command execution and cross-role access. Require human approval for high-impact writes.
