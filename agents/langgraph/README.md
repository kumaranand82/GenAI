# LangGraph patterns

Production patterns for graph-orchestrated agents, from an omni-channel campaign platform stitching 8–9 applications at runtime:

- **State & reducers** — the domain object as graph state; reducers on fields, not nodes.
- **Decisioning** — conditional edges per node; model as judgment layer, non-decision nodes stay pure code.
- **Memory** — checkpointer-backed persistence (Postgres), stateless pods.
- **Loop-stopping & budgets** — iteration caps, token budgets, cost-aware routing.
- **Error routing** — node retries vs graph-level routing on errors written into state.
