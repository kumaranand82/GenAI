# Tokenomics

Cost discipline for LLM systems, treated as a cost / quality / latency trade-off:

- **Model routing** — strong models for planning, cheaper models for execution.
- **Token tracking** — per-agent budgets with alerts that don't false-positive on long loops.
- **Avoiding waste** — re-embed only when key attributes change; batch index refresh over streaming when freshness allows.
