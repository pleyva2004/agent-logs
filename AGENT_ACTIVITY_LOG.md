# Agent Activity Log

> Structured record of subagent work across the three covered repositories. Purpose: make it possible to reconstruct *who did what* across the multi-agent build.

**Coverage starts:** 2026-05-16 (adoption of `agent-logs`). Pre-adoption agent activity is partially reconstructible from Git commit messages and the plan-file's `subagent dispatch` tables, but most subagent-internal verification JSON is no longer recoverable.

## Schema

Each entry follows this structure:

```
| Date       | Session ID                       | Agent name / role          | Assigned task                            | Files / repo area touched          | Output produced                          | Status   | Notes                          |
|------------|----------------------------------|----------------------------|------------------------------------------|------------------------------------|------------------------------------------|----------|--------------------------------|
| YYYY-MM-DD | <session-NNN_short-slug>         | <e.g. ch17 chapter-agent>  | <one sentence>                           | <paths>                            | <commit SHA or file list>                | <status> | <agent-return JSON, gotchas>  |
```

`Status` values: `Accepted` | `Revised` | `Rejected` | `Pending review`.

---

## Pre-adoption backfill (best-effort; from commit history + plan-file)

> Detailed per-agent return values are NOT available for pre-adoption sessions. Entries below are reconstructed from commits and the plan-file's dispatch tables. They represent dispatched-and-merged work; individual verification details are lost.

| Date       | Session ID         | Agent name / role                    | Assigned task                                          | Files / repo area touched                                | Output produced                              | Status   | Notes                                                    |
|------------|--------------------|--------------------------------------|--------------------------------------------------------|----------------------------------------------------------|----------------------------------------------|----------|----------------------------------------------------------|
| 2026-05-14 | (pre-adoption)     | math-foundations v0.1 scaffold       | Build initial manifest + folder skeleton (42 concepts) | `~/.claude/math-foundations/{manifest.json, generate.py, tours/, html/, concepts/}` | Initial commit 5dfa41b                       | Accepted | Foundation for subsequent fleet dispatches.              |
| 2026-05-14 | (pre-adoption)     | math-foundations v1.7 Part 1 specialist | Refactor flat→folder-per-concept; refactor generate.py | `~/.claude/math-foundations/{concepts/<NN>/, generate.py}` | Commit ee9da74                               | Accepted | Enabled write-safe parallel fleet in Part 2.             |
| 2026-05-14 | (pre-adoption)     | math-foundations v1.7 Part 2 fleet (~42 agents in 5 batches of 8-9) | Fill each concept folder with README+lesson.tex+code.py+notebook.ipynb | `~/.claude/math-foundations/concepts/<NN>-<slug>/*` | Commit 798d465                               | Accepted | Per-agent JSON return statuses not preserved.            |
| 2026-05-14 | (pre-adoption)     | math-foundations v1.8 Phase 1 glossary specialist | Build notation.json (157 entries) + generate_notation.py + NOTATION.md + notation.tex | `~/.claude/math-foundations/{notation.json, NOTATION.md, notation.tex, generate_notation.py}` | Commit 2b081fa                               | Accepted | Data layer for Streams A/B/C.                            |
| 2026-05-14 | (pre-adoption)     | math-foundations v1.8 Stream A fleet (~42 agents over batches 1-3 + 4-6) | Add "Symbols you'll see" + Read-aloud + worked-example-first to each concept | `~/.claude/math-foundations/concepts/<NN>-<slug>/{README.md, lesson.tex}` | Commits cb3f0f7 + cb924cb + acd9074         | Accepted | Concepts 26-41 split into a second wave (cb924cb/acd9074). |
| 2026-05-14 | (pre-adoption)     | math-foundations v1.8 Stream B specialist | Pages JS tooltip layer                                 | `~/.claude/math-foundations/{_config.yml, _layouts/, _includes/}` | Commit cb3f0f7                               | Accepted | Jekyll layer for Pages site.                             |
| 2026-05-14 | (pre-adoption)     | math-foundations v1.8 Stream C specialist | Propagate notation key to study-paper skill            | `~/.claude/skills/study-paper/{stages/, templates/notation-extractor.py}` | Commit 2c6f0a5 in skill repo                 | Accepted | Cross-repo update.                                       |
| 2026-05-15 | (pre-adoption)     | chain v2.0 scaffold specialist       | Build 28-chapter scaffold (manifest + chain.{md,tex,ipynb} + generate.py + CI) | `~/first-principles-to-llms/*`                          | Commits 482740d + 79b38a5                    | Accepted | Enabled per-chapter parallel agents in subsequent batches. |
| 2026-05-15 | (pre-adoption)     | chain ch1-7 batch (7 agents in parallel) | Fill chapters 1-7 (Block A — Foundations) | `~/first-principles-to-llms/chapters/ch{01-07}/*` | Commit c1786a0                              | Accepted | Per-agent JSON not preserved.                            |
| 2026-05-15 | (pre-adoption)     | chain ch8-14 batch (7 agents)        | Fill chapters 8-14 (Probability + Information + Stochastic Optimization) | `~/first-principles-to-llms/chapters/ch{08-14}/*`        | Commit 659678c                              | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | chain ch15-21 batch (7 agents)       | Fill chapters 15-21 (Neural networks + sequence models start) | `~/first-principles-to-llms/chapters/ch{15-21}/*`        | Commit 116fab7                              | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | chain ch22-28 batch (7 agents)       | Fill chapters 22-28 (Transformer + pre-train + post-train, incl. tiny-GPT) | `~/first-principles-to-llms/chapters/ch{22-28}/*`        | Commit 78580b7                              | Accepted | Includes ch27 tiny-GPT end-to-end training cell.         |
| 2026-05-15 | (pre-adoption)     | chain v2.1 prep specialist           | Extend manifest to 31 + add Block H stubs              | `~/first-principles-to-llms/{manifest.json, chain.*}`    | Commit 8857983                              | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | chain ch29-31 batch (3 agents in parallel) | Fill RL spine (MDP + DQN/max-ent + PG/GRPO/RLHF-DPO bridge) | `~/first-principles-to-llms/chapters/ch{29,30,31}/*`     | Commit f1e35e0                              | Accepted | Ch 31 includes runnable GRPO loop on Ch 27 tiny GPT.    |
| 2026-05-15 | (pre-adoption)     | chain v4.0A ch27 specialist          | Upgrade ch27 to real torch+MLX GPT-2-small on TinyStories | `~/first-principles-to-llms/chapters/ch27/{torch_gpt.py, mlx_gpt.py, training_run.md}` | Commit 3a77ca2                              | Accepted | Numpy baseline preserved alongside.                      |
| 2026-05-15 | (pre-adoption)     | chain v4.0C prep + 3 chapter agents  | Add Block I (Inference and Serving): ch32-34            | `~/first-principles-to-llms/chapters/ch{32,33,34}/*`     | Commits 32671ee + 035b174                   | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | skill v1.9 specialist                | Stage 7 emits tour artifacts + per-improvement validation | `~/.claude/skills/study-paper/{stages/07-learning-map.md, templates/{tour.*, proof.tex}}` | Commit a352768                              | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | skill v2.0 hardware-detection specialist | Pre-stage 00.0 hardware auto-detection                 | `~/.claude/skills/study-paper/templates/detect-hardware.py` | Commit f6e2469                              | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | skill v3.0 paper-discovery specialist | Pre-stage 00.1 paper auto-discovery (3 matched + 2 explore) | `~/.claude/skills/study-paper/templates/discover-paper.py` | Commit 81a34ee                              | Accepted |                                                          |
| 2026-05-15 | (pre-adoption)     | RLM-blog study Stages 4-7 batch (4 agents in parallel) | Build sandbox + lit review + improvements + learning map for `reinforcing-recursive-language-models` | `~/ai-research-studies/reinforcing-recursive-language-models/*` | Per-paper repo `pleyva2004/reinforcing-recursive-language-models` | Accepted | First skill end-to-end run on a blog source.            |
| 2026-05-16 | (pre-adoption)     | skill v4.0 two-level sandbox specialist | Mandate two-level sandbox for every future study      | `~/.claude/skills/study-paper/{stages/04-sandbox.md, templates/sandbox-{torch,real-lm}-skeleton.py}` | Commit 94cf63b                              | Accepted | Driven by user feedback on SDAR CPU-only finding.       |
| 2026-05-16 | (pre-adoption)     | SDAR study skill orchestrator + Stages 4-7 batch (4 agents in parallel) | Build sandbox + lit review + improvements + learning map for SDAR | `~/ai-research-studies/self-distilled-agentic-reinforcement-learning/*` | Per-paper repo `pleyva2004/self-distilled-agentic-reinforcement-learning` | Accepted |                                                          |
| 2026-05-16 | (pre-adoption)     | SDAR Level 2 retrofit specialist     | Add `torch_sdar.py` + `real_sdar_lora.py` retroactively to SDAR study | `~/ai-research-studies/self-distilled-agentic-reinforcement-learning/sandbox/*` | (in per-paper repo)                         | Accepted | Followed by user-led v7.0.1-v7.0.4 reward-fn iterations. |

## Post-adoption entries (new sessions append here)

| Date       | Session ID                                      | Agent name / role    | Assigned task                  | Files / repo area touched | Output produced | Status | Notes |
|------------|-------------------------------------------------|----------------------|--------------------------------|---------------------------|-----------------|--------|-------|
| 2026-05-16 | `2026-05-16_session-000_agent-logs-system-adopted` | (orchestrator, no subagents) | Create `~/agent-logs/` structure + backfill | `~/agent-logs/*`          | This repo       | Accepted | Adoption session; no subagent dispatches. |
