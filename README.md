Hi, I'm Zeming.

I'm a Python & AI systems engineer focused on **agent execution runtimes**, **OS-level sandboxing**, and **RAG evaluation**.

### Open Source

- **[EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS)** — [#658](https://github.com/EverMind-AI/EverOS/pull/658), [#659](https://github.com/EverMind-AI/EverOS/pull/659), [#674](https://github.com/EverMind-AI/EverOS/pull/674), [#678](https://github.com/EverMind-AI/EverOS/pull/678) (merged): introduced shared `[providers.<name>]` configuration with fail-fast chat and embedding routing (`provider_ref` wired across query, write, probe, and rebuild; pinned against 102 config examples), fixed MemTrace/input-log deletion leaks with a background trace writer, and closed a concurrent delete/search race.
- **[makecindy/cindy](https://github.com/makecindy/cindy)** — [#14686](https://github.com/makecindy/cindy/pull/14686) (merged): fixed `/learn` invocation grant capture for attested Codex skill aliases while keeping fail-closed validation, adding Windows junction cleanup and specific grant rejection reasons.
- **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** — [#3173](https://github.com/HKUDS/DeepTutor/pull/3173), [#3174](https://github.com/HKUDS/DeepTutor/pull/3174) (merged): added atomic document-path remapping across docstore, source pages, and persisted BM25 indexes on KB file/folder moves, plus Unicode quote normalization and `path_revision` conflict reporting for mastery updates.
- **[whitecircle/halo](https://github.com/whitecircle/halo)** — [#378](https://github.com/whitecircle/halo/pull/378) (merged): enforced merged saves (`merge_expert_lora_on_save`) at trainer construction when `modules_to_save` splits tied `lm_head`/`embed_tokens` weights alongside native expert LoRA, with MoE CPU regression tests and PEFT docs.
- **[maximhq/bifrost](https://github.com/maximhq/bifrost)** — [#10650](https://github.com/maximhq/bifrost/pull/10650) (merged): logged once-per-provider warnings when Bedrock primary or realtime HTTP transports reject private-DNS VPC endpoints (including wrapped HTTPS proxy dials via `errors.As`), with Go transport tests and v2.6.0 upgrade notes.
- **[wandb/rai-toolkit](https://github.com/wandb/rai-toolkit)** — [#37](https://github.com/wandb/rai-toolkit/pull/37), [#58](https://github.com/wandb/rai-toolkit/pull/58) (merged): added RAG retrieval relevance and Context Precision / Recall evaluators with unit tests and docs.
- **[ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)** — [#346](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/346) (merged): stabilized L-shape bounding-box least-squares fitting on unseen sides with weak geometric priors, bounded solver fallback, and numerical regression tests.

### Selected Public Projects

- **[capstone-ai-kb](https://github.com/Zeming-Yuan/capstone-ai-kb)** — Dual-path RAG and read-only NL2SQL QA built on a custom ReAct loop. Evaluated on 3,341 Python doc chunks (42 queries; `hit@3=0.79`, `hit@10=0.90`); added CJK retrieval routing and removed reranking after 5 eval runs showed regression (`0.74 → 0.55`).  
  [agent.py](https://github.com/Zeming-Yuan/capstone-ai-kb/blob/main/app/agent.py) · [vector_store.py](https://github.com/Zeming-Yuan/capstone-ai-kb/blob/main/app/vector_store.py) · [evaluation/](https://github.com/Zeming-Yuan/capstone-ai-kb/tree/main/evaluation)

- **[claude-code-memory-system](https://github.com/Zeming-Yuan/claude-code-memory-system)** — Local tiered memory gateway for Claude Code via Hooks and FastMCP, pairing progressive summary injection with on-demand drill-down to bound context cost while preserving source provenance.  
  [hooks/](https://github.com/Zeming-Yuan/claude-code-memory-system/tree/main/hooks) · [mcp-server/](https://github.com/Zeming-Yuan/claude-code-memory-system/tree/main/mcp-server)

- **[english-coach](https://github.com/Zeming-Yuan/english-coach)** — Spaced-repetition learning app (`py-fsrs`, FastAPI, React) with adaptive daily load from 7-day recall accuracy, backup/restore, and 21 Playwright E2E checks.  
  [scheduler.py](https://github.com/Zeming-Yuan/english-coach/blob/dev/app/services/scheduler.py) · [tests/](https://github.com/Zeming-Yuan/english-coach/tree/dev/tests)

### Production Systems (Closed Source)

- **Intranet Agent Execution Platform**: outbound-only WSS hub, fail-closed OS sandboxing (macOS Seatbelt / Linux `bubblewrap` / Windows restricted tokens), and live human takeover & handoff across Web, Desktop, and Android.
- **On-Prem Inference & Enterprise RAG**: OpenAI-compatible gateway across dual ARM64 nodes (vLLM 200K context, memory & thermal backpressure) paired with offline golden-set evals for industrial SOPs.
- **Browser AI Coding Workbench**: subdomain-isolated preview/production origins, atomic static rollouts, and resource-bounded subprocess document extraction.

### Writing

- [手写 RAG 管线的 5 个设计决策](https://juejin.cn/post/7665944296248442906) *(Chinese)*
- [Python 上下文管理器深度剖析](https://juejin.cn/post/7676404079284469796) *(Chinese)*

---

Python · FastAPI · PostgreSQL / SQLite · RAG & Evals · MCP · vLLM · Linux / Docker
