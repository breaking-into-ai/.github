# Current Models, Prices & Framework Notes

**Last updated: June 11, 2026.** This is the living document referenced in the book's preface ("A Note on Perishable Details"). The book's principles don't age; the details below do. Where the printed book and this page disagree, trust this page.

## Model Landscape (June 2026)

The book's sizing advice stands: **use the smallest model that meets your quality bar**, and verify with evals, not vibes.

### Frontier tier (complex reasoning, agent orchestration)

| Model | Input / Output (per 1M tokens) | Notes |
|-------|-------------------------------|-------|
| OpenAI GPT-5.5 | $5.00 / $30.00 | Current OpenAI flagship; cached input $0.50 |
| Anthropic Claude Opus 4.8 | $5.00 / $25.00 | Launched May 2026; 1M-token context at flat rate |
| Google Gemini 3.1 Pro | $2.00 / $12.00 | Strong long-context option |

### Mid tier (the workhorse for most production routes)

| Model | Input / Output (per 1M tokens) | Notes |
|-------|-------------------------------|-------|
| Anthropic Claude Sonnet 4.6 | $3.00 / $15.00 | 1M-token context, no surcharge |
| OpenAI GPT-5.4 | $2.50 / $15.00 | Previous flagship, still excellent |
| Google Gemini 3.5 Flash | $1.50 / $9.00 | Launched May 2026 |

### Small tier (classification, extraction, high-volume simple tasks)

| Model | Input / Output (per 1M tokens) | Notes |
|-------|-------------------------------|-------|
| Anthropic Claude Haiku 4.5 | $1.00 / $5.00 | |
| OpenAI GPT-5.4 Mini | $0.75 / $4.50 | |
| Google Gemini 3.1 Flash-Lite | $0.25 / $1.50 | |
| OpenAI GPT-5.4 Nano | $0.20 / $1.25 | Floor pricing for trivial tasks |

### Cost levers (unchanged in principle since the book went to press)

- **Batch APIs**: ~50% off at all three providers for non-interactive workloads.
- **Prompt caching**: ~90% off cached input tokens (OpenAI and Anthropic).
- **Model routing**: route easy queries to the small tier — the book's Chapter 12 arithmetic still applies, only the numbers improve.

### What changed since the book's snapshot

The book's examples name GPT-4o, o3, and claude-sonnet-4-20250514. Those were current at the time of writing; the model IDs above replace them. Older models are being retired on schedule (e.g., Gemini 2.0 Flash-Lite shut down June 1, 2026) — another reason to **pin model versions and gate upgrades on your eval suite**, exactly as Chapter 12 describes.

## Framework Notes (June 2026)

- **PyTorch** remains the default deep-learning framework — the book's verdict holds.
- **Hugging Face** (Transformers, Datasets, PEFT, TRL) remains the standard library for working with open models.
- **Agent frameworks**: still fragmented, as predicted. LangChain/LangGraph, CrewAI, Pydantic AI, and the provider-native SDKs (OpenAI Agents SDK, Anthropic's Claude Agent SDK) are all active. The book's advice stands: learn the *patterns* (tool use, state, routing, evals), pick one framework, and don't marry it.
- **Evaluation tooling**: LangSmith, Braintrust, DeepEval, and RAGAS all remain current.

## Sources

Pricing compiled June 11, 2026 from provider pages and trackers: [OpenAI pricing](https://openai.com/api/pricing/), [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing). Always confirm against the provider's official page before budgeting.

---

*Spotted something stale? Open an issue or PR — this page exists to be corrected.*
