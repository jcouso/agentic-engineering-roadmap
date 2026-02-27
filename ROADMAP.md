# Juan Roadmap — Agentic Engineering + Model Systems

**Window:** Mar–May 2026 (90 days)  
**Goal:** Become world-class at (1) agentic engineering at scale and (2) practical model systems (fine-tuning + eval + serving) without getting derailed by hype.

---

## 1) North Star

By end of 90 days, you must have:
- 3 production-grade multi-agent systems shipped
- 2 model-system projects (one fine-tune + one eval/serving stack)
- 12 weekly public artifacts (threads, writeups, demos, repos)
- 1 paid offer/package around this capability

No artifact = no progress.

---

## 2) Core Toolchain to Dominate (your upgrade request included)

### CLI Power Stack (non-negotiable)
- `tmux`
- `zsh` + aliases/functions
- `git` + `gh`
- `lazygit`
- `neovim` (for terminal-native edits + motions)
- `jq`, `ripgrep (rg)`, `fd`, `fzf`, `bat`
- `make` or task runner (`just` optional)

### AI/Agent Stack
- Claude Code + Codex + OpenClaw orchestration
- MCP (spec + servers + custom server design)
- Multi-agent patterns: planner / implementer / reviewer / auditor
- Evaluation gates and regression checks

### Model Systems Stack
- Python, PyTorch basics, HuggingFace Transformers/TRL/Unsloth
- `llama.cpp` (local baseline)
- `vLLM` or `SGLang` (serving)
- `lm-evaluation-harness` + custom task evals

---

## 3) Skills You Must Learn Deeply

### Agentic Engineering
1. Orchestration architecture (task graphs, handoffs, isolation)
2. Agent memory design (short/long-term, retrieval discipline)
3. Reliability (idempotency, retries, rollbacks, watchdogs)
4. Security boundaries (permissions, secret isolation, sandboxing)
5. Eval-driven development (tests before autonomy increase)

### ML / AI Systems
1. Fine-tuning fundamentals (LoRA/QLoRA, DPO/GRPO basics)
2. RAG vs fine-tuning decision framework
3. Inference economics (latency, throughput, cost, quantization)
4. Evaluation science (offline benchmark + online task success)
5. Data quality and labeling loop design

---

## 4) 90-Day Execution Plan

## Phase A (Days 1–30) — Foundation + First Shipping
- Build your terminal-native workflow (tmux + lazygit + neovim)
- Ship one real multi-agent pipeline in a real repo
- Stand up local model inference baseline and compare against API models

**Deliverables:**
- D1: `cli-playbook.md` with your exact workflow
- D2: multi-agent repo with measurable throughput gain
- D3: baseline benchmark report (quality/cost/latency)

## Phase B (Days 31–60) — Model Depth + Routing
- Fine-tune one small open model for a domain task
- Build an eval harness with pass/fail gates
- Build a model router (cheap model first, escalate to stronger model)

**Deliverables:**
- D4: fine-tuned model card + eval report
- D5: repeatable eval suite
- D6: routing policy with saved cost and maintained quality

## Phase C (Days 61–90) — Productization + Authority
- Package your system as a repeatable client offer
- Add observability dashboard for agent runs
- Publish a practitioner playbook with architecture and metrics

**Deliverables:**
- D7: offer page + process doc
- D8: monitoring dashboard
- D9: long-form playbook and case studies

---

## 5) Weekly Operating Rhythm

- **Mon:** Plan + define measurable outputs
- **Tue–Thu:** Build (deep work blocks)
- **Fri:** Ship + publish artifact
- **Sat:** Explore one new signal only if it survives 48h filter
- **Sun:** Review, simplify, cut what didn’t move metrics

---

## 6) Anti-Degradation Rules

1. **48-hour adoption rule:** never adopt day-0 hype.
2. **One-in, one-out tools rule:** adding a tool requires removing one.
3. **Weekly artifact rule:** publish or it didn’t happen.
4. **Metric-first rule:** quality/cost/speed must improve or stop.
5. **Scope cap:** max 2 active projects at once.

---

## 7) First 7 Days (Start Now)

### Day 1
- Install/configure tmux + lazygit + neovim profiles for coding + agent monitoring
- Create shell aliases for run/bench/test loops

### Day 2
- Implement first multi-agent task graph on real repo (planner→implementer→reviewer)

### Day 3
- Add eval gates + fail-safe rollback path

### Day 4
- Set up `llama.cpp` local baseline, run 5 task benchmark set

### Day 5
- Document results and adjust routing policy

### Day 6
- Publish technical thread + repo notes

### Day 7
- Retrospective: keep/cut decisions for week 2

---

## 8) High-Quality Resource Starters

- Awesome index: https://github.com/sindresorhus/awesome
- MCP spec: https://github.com/modelcontextprotocol/specification
- MCP servers: https://github.com/modelcontextprotocol/servers
- Transformers: https://github.com/huggingface/transformers
- TRL: https://github.com/huggingface/trl
- Unsloth: https://github.com/unslothai/unsloth
- llama.cpp: https://github.com/ggerganov/llama.cpp
- vLLM: https://github.com/vllm-project/vllm
- LM Eval Harness: https://github.com/EleutherAI/lm-evaluation-harness
- LangGraph: https://github.com/langchain-ai/langgraph
- AutoGen: https://github.com/microsoft/autogen

---

This roadmap is execution-biased on purpose. You don’t need more theory; you need repeated shipping loops with hard metrics.
