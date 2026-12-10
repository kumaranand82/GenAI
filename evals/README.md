# Evals

Evaluation patterns from production agentic systems:

- **Golden datasets** — human-labelled ground truth that grows from production feedback; every escape becomes a regression case.
- **LLM-as-Judge** — scoring pipelines (Gemini/Llama) run before every release, tracked for deviation over time.
- **Living datasets** — user feedback APIs feeding corrections back into the golden set, so quality is measured against reality, not a frozen snapshot.

Write-ups: [Agentic SDLC: the review process that learns from its own escapes](https://www.linkedin.com/in/kumar-anand-2b52b265)
