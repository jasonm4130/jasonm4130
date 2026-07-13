# Jason Matthew

Built AI infrastructure at Squiz from zero: production RAG on AWS and Cloudflare, an S3 Vectors integration AWS featured at re:Invent, defensive patterns for non-deterministic LLM systems.

I want my work to reach beyond one company: open source, tools others build on top of, teaching.

## Currently building

- **[skopia](https://github.com/jasonm4130/skopia)** → [skopia.dev](https://skopia.dev): privacy-first web analytics you self-host on Cloudflare's free tier. No cookies (visitor identity is a daily-rotating HMAC), exact rollups from a Durable Object, 554-byte tracker. AGPL.
- **[games-games-games](https://github.com/jasonm4130/games-games-games)** → [games.jasonmatthew.dev](https://games.jasonmatthew.dev): a RAG rules lawyer for tabletop games. Hybrid retrieval (BM25 + reciprocal rank fusion), cross-encoder reranking, cited answers, and an eval harness that gates every retrieval change.
- **[formrecap-lora-classifier](https://github.com/jasonm4130/formrecap-lora-classifier)** → [lab.formrecap.com](https://lab.formrecap.com): 7 LoRA adapters across 4 model families. Best F1 = 0.961 (Mistral 7B). Dual-deployed: Modal vLLM (calibrated) + Cloudflare Workers AI (edge).
- **formrecap** → [formrecap.com](https://formrecap.com): form abandonment recovery SaaS. ~3KB snippet, 100% Cloudflare-native (D1, KV, Workers, Queues, Durable Objects). Per-customer AES-GCM encryption. 225 automated tests.
- **[pipespy](https://github.com/jasonm4130/pipespy)**: real-time pipeline debugger for the terminal. `pv` shows bytes, pipespy shows your data. Distributed via [homebrew tap](https://github.com/jasonm4130/homebrew-tap).

## Where I write

- **Long-form**: [jasonmatthew.dev](https://jasonmatthew.dev)
- **AI engineering and leadership posts**: [LinkedIn](https://linkedin.com/in/jasonm4130)
- **Short-form**: [@jasonm4130](https://x.com/jasonm4130)
