# Hugo Prat (`hugprat`)

**Local-first AI Infrastructure, Open-Weight Fine-Tuning & Full-Stack Builder** · Barcelona

I build and operate hybrid AI systems combining local GPU clusters (Blackwell DGX Spark GB10 + multi-GPU RTX servers, `vLLM`, `LiteLLM`) with frontier reasoning models like **Grok**.

---

### Production & Commercial Work (Private Repos)

* **[Nuzic](https://nuzic.org) & [PlayNuzic](https://playnuzic.com)** — Full-stack web applications, interactive music-theory platform, and backend APIs built in production with **Cursor + Grok**.
* **Domain-Specific Qwen LoRA (with Grok)** — Currently curating Chain-of-Thought training data and domain reasoning workflows with **Grok** to fine-tune a specialized **Qwen LoRA** model for Nuzic's music-theory system.
* **[Julivert](https://github.com/hugprat/julivert)** *(Public · [julivert.file.cat](https://julivert.file.cat))* — Open-weight Catalan LLM (`Qwen4-35B-A3B` MoE) with auditable 13-gram decontamination, `CLAM` / `CatalanBench` / `banc-oralitat` / `eval250` evaluation, and FP8/BF16 serving.

---

### Open-Source Tooling

#### Grok & Agentic Workflows
* [`grok-search-queue`](https://github.com/hugprat/grok-search-queue) — Zero-dependency prompt queue, web panel, JSON API, and optional `api.x.ai` runner for Grok research batches.
* [`cot-dataset-factory`](https://github.com/hugprat/cot-dataset-factory) — PDF -> Markdown -> enforced `<think>...</think>` CoT synthetic Q&A (Grok / local vLLM) -> ShareGPT pipeline for Qwen LoRA training.
* [`hermes-agent-guardrails`](https://github.com/hugprat/hermes-agent-guardrails) — Loop-breaking guardrails and credential-isolation policy for autonomous local-LLM agents.

#### Local LLM Serving & Multi-GPU Ops
* [`vllm-boot-diagnostics`](https://github.com/hugprat/vllm-boot-diagnostics) — Pre-flight checks for `vLLM` startup traps (hidden OOMs, `TokenizersBackend`, speculative drafter `hidden_size` mismatches).
* [`dgx-spark-llm-ops`](https://github.com/hugprat/dgx-spark-llm-ops) — Unified-memory guardrails, `NVFP4` quantization, and `TRL`/`Unsloth` recipes on Blackwell GB10.
* [`local-ai-gpu-gateway`](https://github.com/hugprat/local-ai-gpu-gateway) — Multi-GPU isolation, exclusive GPU-arbiter pattern, `LiteLLM` `/rerank` routing, and `containerd` disk diagnostics.
* [`openwebui-search-chain`](https://github.com/hugprat/openwebui-search-chain) — FastAPI `Exa -> Keenable -> DuckDuckGo` search-fallback service for OpenWebUI.
* [`litellm-exposure-audit`](https://github.com/hugprat/litellm-exposure-audit) — Read-only security audit script for host Python, venvs, and Docker containers.

#### Multimodal, QA & Applied Pipelines
* [`website-clone-qa-geometric`](https://github.com/hugprat/website-clone-qa-geometric) — Deterministic Playwright fold capture, DOM inspection, and Grok/vLLM visual QA diffing.
* [`playwright-demo-recorder`](https://github.com/hugprat/playwright-demo-recorder) — Scripted product tutorial recorder with animated cursor, callouts, and `timeline.json` voiceover sync.
* [`vineyard-expert-chain`](https://github.com/hugprat/vineyard-expert-chain) — Multi-role viticulture decision chain (`visual -> agronomist -> oenologist -> reasoning director`) over `vLLM`.
* [`local-meeting-diarize`](https://github.com/hugprat/local-meeting-diarize) — Local chunked Whisper STT + `WhisperX`/`Pyannote` GPU speaker diarization pipeline.
