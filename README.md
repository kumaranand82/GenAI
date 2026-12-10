# GenAI — from labs to production agentic systems

Hands-on work by [Kumar Anand](https://github.com/kumaranand82), Senior Staff Engineer with 20+ years building large-scale backend and AI systems. This repo started in 2024 as GenAI labs and has evolved with my production work: agentic systems, evaluation pipelines, and hybrid search at retail scale (22+ banners, 2,500 stores).

## Current focus

| Folder | What it covers |
|---|---|
| [`evals/`](evals/) | Golden datasets, LLM-as-Judge scoring, regression evals that learn from production escapes |
| [`agents/`](agents/) | Agentic RAG routing; LangGraph patterns — decisioning, memory, loop-stopping, budgets |
| [`mcp/`](mcp/) | Model Context Protocol servers and tool design |
| [`tokenomics/`](tokenomics/) | Model routing, token tracking, cost / quality / latency trade-offs |
| [`agentic-sdlc/`](agentic-sdlc/) | Spec-driven development, agentic review, distributed debugging |

## Labs (2024–)

| Folder | What it covers |
|---|---|
| `notebooks/` | Prompt engineering and embedding classification |
| `googlevisionapi/` | Image tagging with Gemini & Vision API |
| `multimodels/` | Multimodal embedding experiments |
| `vectordb/` | Semantic search with vector databases |
| `projects/` | Project experiments |
| `data/` | Test data |

## Writing

- Agentic SDLC: the review process that learns from its own escapes — [LinkedIn](https://www.linkedin.com/in/kumar-anand-2b52b265)
- [Agentic Debugging for Distributed Systems](https://www.linkedin.com/pulse/agentic-debugging-distributed-systems-kumar-anand-dr4lf)

## Setup

Python 3.11+ and Jupyter for notebooks. Cloud labs use Google Cloud (Vertex AI) and Gemini API keys via environment variables — see each folder's README.
