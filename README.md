# agent-communication-layer

## ACL design proposal v0.1
Status: independent review only, not production implementation.
Goal: reduce communication and coordination tokens using shared state, event-driven communication, artifact references and Hybrid Thin Handoff. Program First, Reference First, Pull First, Event First, Local First.

### Review entry points
- [Architecture](docs/ARCHITECTURE.md)
- [Communication](docs/COMMUNICATION.md)
- [Token and quota accounting](docs/TOKEN-OPTIMIZATION.md)
- [Roadmap](docs/ROADMAP.md)
- [References](docs/REFERENCES.md)
- [Review prompt](review/REVIEW-PROMPT.md)
- [Benchmark](review/BENCHMARK.md)
- [Checklist](review/REVIEW-CHECKLIST.md)

Target: four persistent Hermes agents and six Herdr workers; optional local model and central orchestrator. Actual interfaces and quota boundaries require verification. No secrets, no automatic account rotation to bypass limits. Initial goal: 50% reduction in communication overhead, subject to quality-preserving benchmark.
