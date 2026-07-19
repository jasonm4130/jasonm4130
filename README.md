# Jason Matthew

**I build production AI systems and open-source the tooling around them.**

*Principal Engineer at Squiz · Brisbane*

At Squiz I built the AI infrastructure from zero: production RAG on AWS and Cloudflare, ingestion across 1M+ pages, and an S3 Vectors integration AWS featured at re:Invent 2025. Below are the systems and tools I build and ship in the open.

## Currently building

- **[games-games-games](https://github.com/jasonm4130/games-games-games)** → [games.jasonmatthew.dev](https://games.jasonmatthew.dev): a RAG rules lawyer for tabletop games. Hybrid retrieval (BM25 + reciprocal rank fusion), cross-encoder reranking, cited answers, and an eval harness that gates every retrieval change.
- **[formrecap-lora-classifier](https://github.com/jasonm4130/formrecap-lora-classifier)** → [lab.formrecap.com](https://lab.formrecap.com): 7 LoRA adapters across 4 model families, benchmarked head to head. Best F1 = 0.961 (Mistral 7B). Dual-deployed: Modal vLLM (calibrated) + Cloudflare Workers AI (edge).
- **[claude-skills](https://github.com/jasonm4130/claude-skills)**: my Claude Code plugin marketplace. 9 plugins for orchestration guards, tiered deep research, subagent-driven development, ADRs, session retros, handoffs, and cross-provider adversarial review.
- **[skopia](https://github.com/jasonm4130/skopia)** → [skopia.dev](https://skopia.dev): privacy-first web analytics you self-host on Cloudflare's free tier. No cookies (visitor identity is a daily-rotating HMAC), exact rollups from a Durable Object, 554-byte tracker. AGPL.
- **formrecap** → [formrecap.com](https://formrecap.com): form abandonment recovery SaaS. ~3KB snippet, 100% Cloudflare-native (D1, KV, Workers, Queues, Durable Objects). Per-customer AES-GCM encryption. 225 automated tests.
- **[pipespy](https://github.com/jasonm4130/pipespy)**: real-time pipeline debugger for the terminal. `pv` shows bytes, pipespy shows your data. Distributed via [homebrew tap](https://github.com/jasonm4130/homebrew-tap).

## Where I write

- **Long-form**: [jasonmatthew.dev](https://jasonmatthew.dev)
- **AI engineering and leadership posts**: [LinkedIn](https://linkedin.com/in/jasonm4130)
- **Short-form**: [@jasonm4130](https://x.com/jasonm4130)
