# agent-logs — Full Bundle

> Single-file bundle of the complete `agent-logs` archive system. Generated 2026-05-16.
> 
> **To unpack:** each file is delimited by a `=== FILE: <path> ===` line. To recreate the directory structure, split this bundle on those delimiters and write each section to its named path under `agent-logs/`.

## Contents

1. `README.md`
2. `BUILD_HISTORY.md`
3. `AGENT_ACTIVITY_LOG.md`
4. `HUMAN_INTERVENTIONS.md`
5. `DECISION_LOG.md`
6. `ERROR_RECOVERY_LOG.md`
7. `CHECKPOINTING_GUIDE.md`
8. `END_OF_SESSION_HISTORY_PROMPT.md`
9. `session_logs/README.md`
10. `session_logs/SESSION_LOG_TEMPLATE.md`
11. `session_logs/2026-05-16_session-000_agent-logs-system-adopted.md`
12. `agents/process-historian.md`

---

=== FILE: README.md ===

# agent-logs

> External build-history and process-archive repository for three Claude-Code-built repositories: `first-principles-to-llms` (the chain), `math-foundations` (the 42-concept atomic graph), and `~/.claude/skills` (the `study-paper` + `write-latex` skills that produce per-paper study artifacts).

## What this repository is

A separate, dedicated archive of the **development process** behind a family of related repositories that were built via Claude Code and a multi-agent workflow.

It does **not** contain the math content itself — that lives in:

- `~/first-principles-to-llms/` — the 34-chapter chain from set theory to modern LLM training, inference, and serving
- `~/.claude/math-foundations/` — 42 atomic mathematical concepts, each a self-contained folder of README + LaTeX lesson + runnable Python + Jupyter notebook
- `~/.claude/skills/` — the Claude Code skills (`study-paper`, `write-latex`) that take a paper and produce 7+ layered study artifacts published to a per-paper GitHub repo

It also does not contain the per-paper study repos derived from the skill (`pleyva2004/elf-embedded-language-flows`, `pleyva2004/rethinking-rl-llm-reasoning-sparse-policy-selection`, `pleyva2004/reinforcing-recursive-language-models`, `pleyva2004/self-distilled-agentic-reinforcement-learning`) — those are downstream artifacts of the skill, and their development is logged here alongside the skill's evolution.

## Why this exists

A finished artifact alone does not show:

- **How** the system was developed (sequence of work sessions, batched dispatches, course corrections)
- **How** agents were directed (subagent prompts, batching strategy, division of labor)
- **How** quality was enforced (verification gates, validation scripts, CI checks)
- **How** human judgment shaped the output (interventions, redirections, accepted vs rejected outputs)
- **How** the project evolved through iteration (v0 → v1 → v1.7 → v1.8 → v2.0 → ...)
- **Where** errors, drift, and recovery happened (and what was learned)

The math-content repositories show the *what*. This repository shows the *how* — the credible, deconstructable process record behind it.

## What problem it solves

Without a process archive, a multi-agent build looks like a black box:

> "I launched some agents, spent some tokens, and a finished repo fell out."

That framing is both incomplete and misleading. The actual development involved:

- Multiple sequential plan iterations (`~/.claude/plans/seed-wise-piglet.md` accumulated v1.0 → v7.0 addenda)
- Per-deliverable subagent dispatch with explicit per-agent contracts
- Human verification gates between batches
- Repeated corrections (e.g. "Paul" → "Pablo" mass rename, "fellowship/interview" → "general learning" reframe, "CPU-only by design" → two-level sandbox retrofit)
- Failed approaches discovered through measurement (e.g. SDAR bootstrap problem in `findings.md` §2.6)

`agent-logs` preserves this richer history so it can be cited later — in a portfolio writeup, a process retrospective, a teaching moment, or simply self-recall after months have passed.

## How to use this repository

After each meaningful Claude Code work session on any of the three covered repos:

1. **Create a session log** in `session_logs/` using the template (or have Claude do it via the historian agent — see `agents/process-historian.md` and `END_OF_SESSION_HISTORY_PROMPT.md`).
2. **Update the long-running logs** as warranted:
   - `BUILD_HISTORY.md` if a major milestone happened
   - `AGENT_ACTIVITY_LOG.md` for the agents involved
   - `HUMAN_INTERVENTIONS.md` if you redirected, rejected, or steered an agent
   - `DECISION_LOG.md` if a meaningful design / workflow / quality decision was made
   - `ERROR_RECOVERY_LOG.md` if something broke and was fixed
3. **Pair with Git checkpoints** in the underlying repos — see `CHECKPOINTING_GUIDE.md`.

A typical end-of-session workflow:

```text
# In Claude Code, paste:
cat ~/agent-logs/END_OF_SESSION_HISTORY_PROMPT.md
# (or @-reference it). Claude follows the historian-agent role
# and updates the archive accordingly.
```

## Repository layout

```
agent-logs/
  README.md                          ← you are here
  BUILD_HISTORY.md                   ← high-level milestone timeline
  AGENT_ACTIVITY_LOG.md              ← per-agent work record
  HUMAN_INTERVENTIONS.md             ← record of human steering moments
  DECISION_LOG.md                    ← architectural / workflow / quality decisions
  ERROR_RECOVERY_LOG.md              ← things that broke + how fixed
  CHECKPOINTING_GUIDE.md             ← Git commit + branch strategy
  END_OF_SESSION_HISTORY_PROMPT.md   ← copy-paste prompt for end of session
  session_logs/
    README.md                        ← session-log conventions
    SESSION_LOG_TEMPLATE.md          ← reusable per-session template
    <YYYY-MM-DD>_session-<NNN>_<title>.md
  agents/
    process-historian.md             ← the historian-agent spec
```

## Core philosophy

This archive preserves an **accurate, useful, and honest** record — not a performative or inflated one.

Specifically:

- **Directly observable facts** are preferred over inferences.
- **Inferences** are allowed when clearly labeled as such.
- **Unknowns** are explicitly marked unknown rather than fabricated.
- **Failed attempts** and **course corrections** are recorded as first-class history, not airbrushed out.
- **Negative results** (e.g. the SDAR bootstrap problem in `~/ai-research-studies/self-distilled-agentic-reinforcement-learning/findings.md`) are documented with the same rigor as successes — because they are the actual evidence of process maturity.
- **Generic narration** ("worked on the repo", "made improvements") is avoided. Every entry should be specific enough that a reader can reconstruct what actually happened.

A reader of this archive in 12 months should be able to answer the question:

> "What did Pablo actually do here, and how did he do it?"

without having to ask.


=== FILE: BUILD_HISTORY.md ===

# Build History

> Chronological milestone timeline across the three covered repositories. Not every commit is a milestone; milestones are inflection points where the system's capability, scope, or design changed meaningfully.

Format for each entry:

```
## YYYY-MM-DD — <Milestone title>
- **Repo:** <which repo(s)>
- **Objective:** <what this milestone was trying to achieve>
- **What changed:** <the substantive change to the repo>
- **Agents involved:** <if known; "unknown" otherwise>
- **Key human decisions / interventions:** <if known>
- **Why this mattered:** <its significance in the larger arc>
- **Next step it created:** <what became possible / necessary as a result>
- **Evidence / source:** <commit SHAs, plan-file addendum, session-log link>
```

---

## 2026-05-14 — `math-foundations` v0.1 framework
- **Repo:** `~/.claude/math-foundations`
- **Objective:** Establish the canonical atomic-concept structure: 42 mathematical concepts as a DAG, indexed by `manifest.json`, each with its own folder.
- **What changed:** Initial commit creating `manifest.json` (42 concept entries), repo scaffolding (`generate.py`, `tours/`, `html/`), and empty per-concept folders.
- **Agents involved:** Unknown (likely a scaffold specialist + manifest specialist).
- **Key human decisions:** Concept count fixed at 42; folder-per-concept (vs flat) structure chosen.
- **Why this mattered:** Created the substrate every subsequent enhancement (subagent fleet, notation glossary, study-paper cross-links) builds on.
- **Next step it created:** Populate the 42 folders with substantive content (v1.7 Part 2).
- **Evidence / source:** `git log --oneline` 5dfa41b "Initial commit: math-foundations v0.1 framework".

## 2026-05-14 — `math-foundations` v1.7 Part 1: folder-per-concept restructure
- **Repo:** `~/.claude/math-foundations`
- **Objective:** Refactor from flat `concepts/<NN>.md` + `code/<NN>.py` to folder-per-concept holding four artifacts (README, lesson.tex, code.py, notebook.ipynb).
- **What changed:** Migration of all 42 concept skeletons into folders; `generate.py` refactored to emit folder layout; CI workflow extended for per-concept LaTeX compile.
- **Agents involved:** Single scaffold specialist (per v1.7 plan, Phase 1).
- **Key human decisions:** All four artifacts kept (not redundant — README is browse surface, .tex is printable, .py is runnable witness, .ipynb is interactive).
- **Why this mattered:** Made the fleet-fill in Part 2 possible without write-conflicts (each agent owns one folder).
- **Next step it created:** Dispatch 5 parallel batches of 8–9 subagents to fill all 42 folders.
- **Evidence / source:** ee9da74 "v1.7 Part 1: folder-per-concept restructure + generator refactor"; plan-file v1.7 Part 1 spec.

## 2026-05-14 — `math-foundations` v1.7 Part 2: subagent fleet fills 42 concepts
- **Repo:** `~/.claude/math-foundations`
- **Objective:** Populate every concept folder with substantive content via parallel subagent dispatch.
- **What changed:** 42 concept folders gain README.md (~600-2000 words each), lesson.tex (~3-6 typeset pages), code.py (CPU-runnable <30s), notebook.ipynb (valid JSON, 6+ cells).
- **Agents involved:** 42 subagents in 5 sequential batches (~8-9 per batch). Per-agent contract: one folder, four artifacts, no git/no installs, strict verification before returning.
- **Key human decisions:** Per-deliverable parallelism (1 agent = 1 concept) rather than per-batch (1 agent = many concepts). Locked in to maximize parallelism and minimize per-prompt scope.
- **Why this mattered:** Turned a 42-folder skeleton into a substantive learning resource in one wall-clock day.
- **Next step it created:** Render lesson PDFs (CI), add SVG dependency graph, add notation glossary.
- **Evidence / source:** 798d465 "v1.7 Part 2: subagent fleet fills 42 foundation concepts"; v1.7 plan-file Part 2 batching table.

## 2026-05-14 — `math-foundations` v1.8 Phase 1: master notation glossary (157 entries)
- **Repo:** `~/.claude/math-foundations`
- **Objective:** Build the data layer that every later math-novice support feature consumes: a single source-of-truth glossary of all mathematical notation used across the 42 lessons.
- **What changed:** New `notation.json` (157 entries), `generate_notation.py` (markdown + LaTeX emitters), `NOTATION.md`, `notation.tex` → `notation.pdf` (CI-rendered).
- **Agents involved:** Single glossary specialist subagent.
- **Key human decisions:** Glossary ships first (Phase 1) before any of the consuming streams (A/B/C) dispatch.
- **Why this mattered:** Gave the `study-paper` skill's `notation-extractor.py` template a canonical glossary URL to cite, making per-paper notation key auto-generation possible.
- **Next step it created:** Streams A (per-concept "Symbols you'll see" + Read-aloud + worked-example), B (Pages JS tooltips), C (study-paper skill propagation).
- **Evidence / source:** 2b081fa "v1.8 Phase 1: master notation glossary (157 entries)"; v1.8 plan-file Phase 1.

## 2026-05-14 — `math-foundations` v1.8 Phase 2 Streams A/B/C delivered
- **Repo:** `~/.claude/math-foundations`
- **Objective:** Apply the glossary across 42 lessons, ship Pages tooltip layer, propagate notation key to study-paper skill.
- **What changed:** 42 concept READMEs gain "Symbols you'll see" section; 42 lesson.tex gain `\emph{Read aloud:}` lines after equations + worked-example-first restructure; Jekyll config + JS tooltip layer added; study-paper skill templates updated.
- **Agents involved:** Stream A = 5 batches × 8-9 agents = ~42 subagents; Stream B = 1 Pages-JS specialist; Stream C = 1 skill-update specialist. Streams A/B/C dispatched in parallel.
- **Why this mattered:** Made the foundations accessible to math novices, not just researchers. Closed the loop on math-foundations as a teaching resource.
- **Next step it created:** Reduce CI friction (advisory `bodies` job; idempotent `generate.py`).
- **Evidence / source:** cb3f0f7 "v1.8 Phase 2: Streams A (batches 1-3) + B + C delivered"; cb924cb + acd9074 (Stream A continuation for concepts 26-41).

## 2026-05-14 — `study-paper` skill: stages 0-8 progressively wired
- **Repo:** `~/.claude/skills/study-paper`
- **Objective:** Build a Claude Code skill that turns one paper into 7+ layered artifacts ending with a published GitHub repo.
- **What changed:** Stages 0-5 (ingest → lit review) shipped initially. Stage 6 (Suggest Improvements) added as new stage; Publish bumped to Stage 7. Stage 7 (Learning Map) added; Publish bumped to Stage 8.
- **Agents involved:** Skill-build specialist subagents (one per stage typically).
- **Key human decisions:** Insert new stages by renumbering, not by sidelining; preserve sequential pipeline.
- **Why this mattered:** Each stage addition expanded what "studying a paper" produces. By end of v1.x, a single `/study-paper <url>` invocation produces 7+ artifacts.
- **Next step it created:** v1.9 (per-paper tour + improvement validation), v2.0 (hardware detection), v3.0 (paper auto-discovery), v4.0 (two-level sandbox).
- **Evidence / source:** Skill git log: 3dd5354 initial, d18fceb publish, ecdd22f lit review, 50a7c87/0f621e1/6e65df3/1b108fd Stage 6, 52c6eae/bf4d632 Stage 7.

## 2026-05-15 — `first-principles-to-llms` chain repo: 28-chapter skeleton
- **Repo:** `~/first-principles-to-llms`
- **Objective:** A NEW separate repo: rigorous proof-and-code chain from set theory (Ch 1) to RLHF/DPO post-training (Ch 28).
- **What changed:** Repo scaffolded with `manifest.json` (28 chapters), `chain.{md,tex,ipynb}`, `generate.py`, render-workflow CI.
- **Agents involved:** Single scaffold specialist (per v2.0 plan, Phase 1).
- **Key human decisions:** 28 chapters total; three synchronized forms (Markdown + LaTeX→PDF + Jupyter); each chapter contributes blocks via marker pairs so parallel agents don't collide.
- **Why this mattered:** Established the structural pattern that ch1-28 (and later ch29-31 and ch32-34) chapter-batch agents would fill.
- **Evidence / source:** 482740d "scaffold: 28-chapter chain skeleton"; 79b38a5 "scaffold: chapter staging dirs + merge_chapters() in generate.py"; v2.0 plan-file.

## 2026-05-15 — `first-principles-to-llms` chain repo: ch1-28 filled in 4 parallel batches of 7
- **Repo:** `~/first-principles-to-llms`
- **Objective:** Populate all 28 chapters with substantive proofs + runnable code.
- **What changed:** 28 chapter folders gain content.md, content.tex, cells.json. `generate.py` merges into chain.{md,tex,ipynb}. CI compiles chain.pdf + nbconvert chain.html.
- **Agents involved:** 28 subagents in 4 sequential batches of 7 (parallel within each batch).
- **Key human decisions:** Per-chapter agent ownership; marker-delimited append-only blocks for write-safety; chain.ipynb ends with a real tiny-GPT training run (not pseudocode).
- **Why this mattered:** End-to-end proof+code chain achieved in one wall-clock day. Reads like a textbook but actually runs in Jupyter.
- **Next step it created:** Mass-rename Paul → Pablo (7c8676e); reframe ch31 for general learning (679aab4); add RL spine (v2.1).
- **Evidence / source:** c1786a0 (ch1-7), 659678c (ch8-14), 116fab7 (ch15-21), 78580b7 (ch22-28).

## 2026-05-15 — Author rename: Paul → Pablo (mass sed across all artifacts)
- **Repo:** `~/first-principles-to-llms` (and propagated to other repos that referenced the author)
- **Objective:** Correct an author-name error that had been baked into chain.{tex,md,ipynb} and other generated artifacts.
- **What changed:** sed-replacement across all .tex/.md/.ipynb files.
- **Key human decisions / interventions:** User explicitly flagged the error early in the session; correction was non-negotiable.
- **Why this mattered:** Records that human review caught an author-attribution error before it propagated further. A small but real example of the human-in-the-loop value.
- **Evidence / source:** 7c8676e "fix: author Paul → Pablo in chain.{tex,md,ipynb}".

## 2026-05-15 — `first-principles-to-llms` v2.1: RL spine (Ch 29-31)
- **Repo:** `~/first-principles-to-llms`
- **Objective:** Add the RL block (MDPs → DQN/max-ent → policy gradient/GRPO/RLHF-DPO bridge), with Ch 31 climaxing in a real GRPO loop on the Ch 27 tiny GPT.
- **What changed:** manifest extended to 31; Block H added; ch29/ch30/ch31 staging dirs populated; chain.{md,tex,ipynb,pdf,html} regenerated.
- **Agents involved:** 1 prep specialist (scaffold extend) + 3 chapter agents in one parallel batch (Ch 29, Ch 30, Ch 31).
- **Key human decisions:** Ch 31 must be the alignment chapter; the GRPO loop on the tiny GPT is the climax cell.
- **Why this mattered:** The chain now actually carries RL with the same rigor as the rest, ending in a runnable alignment loop.
- **Evidence / source:** 8857983 (scaffold extend), f1e35e0 (ch29-31 content), 679aab4 (ch31 reframe to drop fellowship language — a follow-up human-driven correction).

## 2026-05-15 — `first-principles-to-llms` v4.0A: ch27 upgraded to real torch+MLX GPT
- **Repo:** `~/first-principles-to-llms`
- **Objective:** Replace ch27's pure-numpy tiny GPT (18K params, structural-only) with a real ~30M-param torch+MLX GPT-2-small-class model trained on TinyStories.
- **What changed:** chapters/ch27/torch_gpt.py + mlx_gpt.py + training_run.md added; numpy baseline preserved.
- **Agents involved:** Single torch+MLX specialist (per v4.0A plan).
- **Why this mattered:** Made Ch 27's training section qualitatively faithful — the model actually generates coherent text.
- **Evidence / source:** 3a77ca2 "ch27 v4.0A: real torch+MLX GPT (~30M params) on TinyStories; numpy baseline preserved".

## 2026-05-15 — `first-principles-to-llms` v4.0C: inference block (Ch 32-34)
- **Repo:** `~/first-principles-to-llms`
- **Objective:** Add Block I (Inference and Serving): KV cache + speculative decoding + quantization with measured benchmarks.
- **What changed:** manifest extended to 34; chain artifacts regenerated; per-chapter benchmark cells.
- **Agents involved:** 1 prep specialist + 3 chapter agents in one parallel batch.
- **Why this mattered:** Chain now covers the full LLM lifecycle (foundations → training → alignment → serving).
- **Evidence / source:** 32671ee (scaffold extend), 035b174 (ch32-34 content); 5aa1cd8 (CI fix for push race).

## 2026-05-15 — `study-paper` skill: v1.9 + v2.0 + v3.0 landed in one day
- **Repo:** `~/.claude/skills/study-paper`
- **Objective:** Three independent skill upgrades shipped same-day.
  - v1.9: per-paper tour artifacts (md/tex/ipynb) + per-improvement validation (PROOF or MEASUREMENT)
  - v2.0: hardware detection auto-tiers sandbox sizing
  - v3.0: `/study-paper` with no args auto-discovers a recent paper (3 matched + 2 explore)
- **What changed:** Stage 7 emits tour + proofs; new `detect-hardware.py` template; new `discover-paper.py` template + Pre-stage 00.1.
- **Why this mattered:** Skill graduated from "manually provide a URL" to "tell me what's interesting in the last 30 days, sized to my hardware".
- **Evidence / source:** a352768 (v1.9), f6e2469 (v2.0), 81a34ee (v3.0); v1.9/v2.0 plan addenda.

## 2026-05-15 — Per-paper study artifact: `reinforcing-recursive-language-models` (RLM blog study)
- **Repo:** `~/ai-research-studies/reinforcing-recursive-language-models/`
- **Objective:** First end-to-end run of the `/study-paper` skill on a blog (alphaXiv) source.
- **What changed:** 7+ artifact dirs scaffolded by skill pipeline; published as `pleyva2004/reinforcing-recursive-language-models`.
- **Agents involved:** Skill orchestrator (Stages 0-3 sequential) + 4-agent parallel batch (Stages 4-7).
- **Why this mattered:** Validated the skill on a non-arxiv source. Established the per-deliverable-parallel pattern reused by SDAR study.
- **Evidence / source:** Plan-file v3.0; presence of study dir under `~/ai-research-studies/`.

## 2026-05-16 — `study-paper` v4.0: two-level sandbox mandate
- **Repo:** `~/.claude/skills/study-paper`
- **Objective:** Make every future study produce BOTH Level 1 (CPU baseline, runs anywhere) AND Level 2 (hardware-upsized, uses detected tier).
- **What changed:** `stages/04-sandbox.md` gains "Step 0.5: Plan the two-level sandbox" mandate; new `templates/sandbox-torch-skeleton.py` + `templates/sandbox-real-lm-skeleton.py`; SKILL.md + README.md updated.
- **Key human interventions:** User questioned why SDAR `findings.md` said "GPU isn't used; CPU-only by design" when hardware tier was `tier_mid_gpu`. This question drove the v4.0 upgrade.
- **Why this mattered:** Structural fix — future studies no longer leave the detected GPU unused.
- **Evidence / source:** 94cf63b "v4.0: Stage 4 mandates two-level sandbox".

## 2026-05-16 — Per-paper study: `self-distilled-agentic-reinforcement-learning` (SDAR study + Level 2 retrofit)
- **Repo:** `~/ai-research-studies/self-distilled-agentic-reinforcement-learning/`
- **Objective:** Discover SDAR via v3.0 paper-discovery; produce 7+ artifacts; then RETROFIT it with Level 2 sandboxes (v6.1, v7.0).
- **What changed:** Full skill pipeline produced Stages 1-8 outputs; `sandbox/torch_sdar.py` (~30M-param GPT on MPS) + `sandbox/real_sdar_lora.py` (LoRA on Qwen 2.5 1.5B) added retroactively; `findings.md` §1.1-1.3 (paper reproductions) + §2.1-2.3 (improvement measurements) + §2.4-2.6 (Level 2 results, including the SDAR bootstrap problem) written.
- **Key human interventions:** Multiple iterations on the LoRA reward function (v7.0.1 → v7.0.2 → v7.0.3 → v7.0.4) driven by the user reporting the actual measured numbers and asking for diagnosis.
- **Why this mattered:** The SDAR study is the first one with Level 2 results AND with a documented negative finding. §2.6 "SDAR bootstrap problem" is the most durable scientific contribution of the run.
- **Evidence / source:** Per-paper repo `pleyva2004/self-distilled-agentic-reinforcement-learning`; commits a9129d6 (§2.6 write-up); plan-file v6.0, v6.1, v7.0.

## 2026-05-16 — `agent-logs` system adopted
- **Repo:** `~/agent-logs/` (NEW)
- **Objective:** Establish external process-archive for the three covered repos and future work.
- **What changed:** This repo created with full archive structure + historian-agent spec + backfill of observable history.
- **Why this mattered:** From this point forward, every meaningful Claude Code session produces a session log + targeted long-log updates, creating a durable, deconstructable process history.
- **Evidence / source:** This file; `session_logs/2026-05-16_session-000_agent-logs-system-adopted.md`.


=== FILE: AGENT_ACTIVITY_LOG.md ===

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


=== FILE: HUMAN_INTERVENTIONS.md ===

# Human Interventions

> Record of moments where the human (Pablo) made a meaningful decision, redirected an agent, rejected an output, clarified an objective, adjusted standards, or otherwise shaped the outcome. These are NOT speculative — only entries with direct evidence in session context, plan-file addenda, or commit messages are recorded.

## Schema

```
## YYYY-MM-DD — <Intervention title>
- **Session ID:** <session-NNN if known, else "(pre-adoption, reconstructed)">
- **Context:** <what the agent / system was doing when intervention occurred>
- **The intervention:** <what the human said, decided, or did>
- **Why intervened:** <reason — captured from session context, not invented>
- **Result:** <what changed as a consequence>
- **Downstream effect on repo / process:** <what this rippled into>
- **Evidence:** <commit SHA, plan-file addendum, session-log link>
```

---

## Pre-adoption backfill (only entries with direct evidence)

## 2026-05-15 — Author rename: "Paul" → "Pablo" across all chain artifacts
- **Session ID:** (pre-adoption, reconstructed from commit)
- **Context:** Chain repo chapters had been generated with "Paul Leyva" as author in `.tex`/`.md`/`.ipynb` files (likely a default that crept in during scaffold generation).
- **The intervention:** User explicitly corrected the name early in the session: it should be Pablo Leyva, not Paul.
- **Why intervened:** Author attribution must be correct.
- **Result:** `sed` replacement run across all `.tex`/`.md`/`.ipynb` files in the chain repo. Same rename later applied to the SDAR study repo.
- **Downstream effect:** Saved the error from being baked into the published `chain.pdf` / `chain.html`. Established the convention that the user reviews author attribution.
- **Evidence:** Commit 7c8676e "fix: author Paul → Pablo in chain.{tex,md,ipynb}" (chain repo).

## 2026-05-15 — Reframe Ch 31 to drop fellowship/interview/brainstorm language
- **Session ID:** (pre-adoption, reconstructed)
- **Context:** Ch 31 (the RL alignment chapter, the spine's climax) initially shipped with framing that referenced the Anthropic RL Research Fellowship interview brainstorm context.
- **The intervention:** User asked that all fellowship/interview/brainstorm language be removed from the chain artifacts; the chain should read as a general-learning resource, not as fellowship prep.
- **Why intervened:** The chain is a portable artifact; fellowship-specific framing would limit its audience and signal a narrower purpose than intended.
- **Result:** Ch 31's framing rewritten to general-learning language. Same rule retroactively applied to the chain README and propagated as a convention to future study repos.
- **Downstream effect:** Established the rule that all artifacts use general-learning framing. v3.0 RLM blog study and v6.0 SDAR study were written under this rule from the start.
- **Evidence:** Commit 679aab4 "ch31: reframe as general learning (drop fellowship/interview language)".

## 2026-05-15 — User authorizes new public repos via the SSH-only / no-PAT / no-gh workflow
- **Session ID:** (pre-adoption, reconstructed)
- **Context:** Skill needed to create per-paper GitHub repos for study artifacts.
- **The intervention:** User specified preferences: SSH push only (no PAT, no `gh` CLI authentication); user clicks the pre-filled GitHub URL to create the empty repo; orchestrator then pushes via SSH. SSH key registered as `pleyva2004` on GitHub.
- **Why intervened:** Operational preference; keeps credentials out of agent flow.
- **Result:** Skill's Stage 8 (Publish) follows this exact pattern. Every published study repo (ELF, Akgül, RLM-blog, SDAR) went up via this workflow.
- **Downstream effect:** Became a durable convention. Subagents are explicitly told "do NOT git add/commit/push — the orchestrator handles git" (matches `feedback_subagent_parallelism.md` memory).
- **Evidence:** Recorded in `~/.claude/projects/-home-pleyv/memory/*.md`; pattern visible across all study-repo Stage-8 commits.

## 2026-05-16 — User questions "CPU-only by design" framing in SDAR findings.md
- **Session ID:** (pre-adoption, reconstructed)
- **Context:** SDAR study's initial `findings.md` documented the sandbox results as "CPU-only by design", but hardware tier in `metadata.json` was `tier_mid_gpu`.
- **The intervention:** User flagged the inconsistency and asked why the GPU isn't being used.
- **Why intervened:** "CPU-only by design" misrepresented the situation; it was actually a default choice by the sandbox-build agent, not a hardware constraint.
- **Result:** v7.0 two-level sandbox upgrade landed in the `study-paper` skill (mandates Level 1 + Level 2 for every future study); SDAR study retrofitted with `torch_sdar.py` + `real_sdar_lora.py` Level 2 sandboxes.
- **Downstream effect:** Structural fix that affects every future study, not just SDAR. Recorded as plan-file addendum v7.0.
- **Evidence:** Commit 94cf63b in skill repo "v4.0: Stage 4 mandates two-level sandbox"; SDAR repo received Level 2 retrofit; plan-file v7.0 + v6.2 addenda.

## 2026-05-16 — User drives v7.0.1 → v7.0.4 reward-function iteration on SDAR `real_sdar_lora.py`
- **Session ID:** (pre-adoption, reconstructed from chat-arc summary)
- **Context:** Level 2 SDAR sandboxes showed reward saturation on M4 Pro Mac across multiple runs.
- **The intervention:** User repeatedly ran the patched script locally and reported actual measured numbers. Asked for diagnosis at each iteration:
  - v7.0.1 patch: F1 threshold 0.7 + length penalty → still 2.000 (saturated)
  - v7.0.2 patch: exact-match-only → still 2.000 (Qwen quotes verbatim)
  - v7.0.3 patch: shortened gold_sentence to key phrase → finally 1.000 (goldilocks baseline)
  - v7.0.4 patch: teacher prompt includes exact gold quote → reward flat at 1.000, Δ_t widens to -0.661, but no improvement
- **Why intervened:** User has access to the real M4 Pro environment; agent's predicted reward behavior didn't match. Without user reporting, the bug pattern (Qwen's instruction-following defeats naive F1-threshold rewards) would not have surfaced.
- **Result:** Each iteration narrowed the failure mode. The final iteration (v7.0.4) exposed the SDAR bootstrap problem — the durable scientific finding.
- **Downstream effect:** `findings.md` § 2.4 / § 2.5 / § 2.6 written, including the "SDAR bootstrap problem (the real finding)" subsection documenting why gate-attenuated SDAR can't reverse student direction without (a) pre-SFT cold start, (b) reverse-KL distillation, or (c) high-temperature exploration.
- **Evidence:** Plan-file v7.0 → v7.0.4 addenda; SDAR repo commits leading up to a9129d6 (§2.6 write-up); per-paper `findings.md` §2.6.

## 2026-05-16 — User asks for honest write-up of negative SDAR result
- **Session ID:** (pre-adoption, reconstructed)
- **Context:** v7.0.4 showed flat reward with widening teacher-student gap — SDAR didn't improve over baseline.
- **The intervention:** User asked for "Option A and B" — both write `findings.md` §2.6 documenting the failure mode AND patch the prototype to reflect what was learned.
- **Why intervened:** User wanted the negative result documented as a first-class finding, not airbrushed out.
- **Result:** §2.6 "SDAR bootstrap problem (the real finding)" written with measured numbers, comparison table, "what v7.0.4 actually establishes", and three concrete workaround paths for future readers.
- **Downstream effect:** Establishes the precedent that negative results in this archive get the same rigor as successes. Influences how future findings.md sections are written.
- **Evidence:** Commit a9129d6 ("findings §2.6: v7.0.4 final results expose the SDAR bootstrap problem...").

---

## Post-adoption entries (new sessions append here)

(No post-adoption interventions yet. This section will grow as future sessions occur and the historian agent populates entries.)


=== FILE: DECISION_LOG.md ===

# Decision Log

> Architectural, editorial, workflow, and quality-control decisions made over the lifetime of the three covered repositories. Each entry distinguishes:
> - **Directly stated** (the user explicitly chose this, recorded in plan-file or session context)
> - **Strongly inferable** (the choice is visible in commits or repo structure but not explicitly recorded as a decision)
> - **Unknown / needs confirmation** (the result is observed but the rationale is not)

## Schema

```
## <Decision title>
- **Date:** YYYY-MM-DD
- **Session ID:** <session-NNN if known, else "(pre-adoption)">
- **Problem solved:** <what question this decision answered>
- **Alternatives considered:** <if any are visible in plan-file or session>
- **Final choice:** <the decision>
- **Rationale:** <why this option won>
- **Impact on future work:** <what this constrains or enables>
- **Confidence:** <Directly stated | Strongly inferable | Unknown>
- **Evidence:** <plan-file addendum, commit SHA, session-log link>
```

---

## Three covered repos kept SEPARATE (math-foundations, chain, study-paper skill)
- **Date:** Established by 2026-05-14 (math-foundations exists), 2026-05-15 (chain exists).
- **Session ID:** (pre-adoption)
- **Problem solved:** Should atomic math concepts, the synthesized chain, and the per-paper learning skill all live in one mega-repo or as separate repos?
- **Alternatives considered:** Combined mega-repo (mentioned in v1.6 plan-file as cross-link structure).
- **Final choice:** Three separate repos, cross-linked by stable URL.
- **Rationale:** Each has a different scope and audience. math-foundations is a reusable atomic graph cited by many studies. The chain is a single narrative artifact. The skill is infrastructure. Keeping them separate keeps each one publishable on its own.
- **Impact on future work:** Every per-paper study repo cross-links to BOTH math-foundations and the chain via stable URLs, not duplicated content.
- **Confidence:** Strongly inferable (repo structure + plan-file v1.6 cross-link section).
- **Evidence:** Repo separation directly observable on disk; v1.6 plan-file mandates cross-link by stable URL.

## Folder-per-concept (math-foundations v1.7)
- **Date:** 2026-05-14
- **Session ID:** (pre-adoption)
- **Problem solved:** Flat `concepts/<NN>.md` + `code/<NN>.py` layout couldn't hold the 4-artifact set (README, lesson.tex, code.py, notebook.ipynb).
- **Alternatives considered:** Keep flat, add suffixes (`<NN>-lesson.tex`, `<NN>-notebook.ipynb`). Rejected because it pollutes the top-level listing and makes parallel agent writes harder.
- **Final choice:** One folder per concept, four files inside.
- **Rationale:** Each concept becomes a self-contained unit; parallel agents write into disjoint folders; CI can matrix-build per-concept PDFs.
- **Impact on future work:** Made v1.7 Part 2 subagent fleet possible without write-conflicts.
- **Confidence:** Directly stated (v1.7 plan-file Part 1 spec).
- **Evidence:** Commit ee9da74 + v1.7 plan-file.

## Per-deliverable parallelism over per-agent batching
- **Date:** Established for v1.7 Part 2 (2026-05-14), reinforced throughout.
- **Session ID:** (pre-adoption)
- **Problem solved:** Should one agent write many concepts, or one agent per concept?
- **Alternatives considered:** Per-study agent batching (1 agent juggles ~5 deliverables).
- **Final choice:** Per-deliverable. 1 agent = 1 concept/proof/measurement.
- **Rationale:** "Per-deliverable subagents…each agent owns one file…prompts stay tight (~400-700 tokens each) and verification is local. Per-study subagents…prompts balloon, judgment-call surface area triples, and a single failure forces a full retry." (Plan-file v1.9 explicit justification.)
- **Impact on future work:** Every fleet dispatch since uses this pattern. 28-chapter chain build, 42-concept fleet, 4-agent Stages 4-7 study batches.
- **Confidence:** Directly stated.
- **Evidence:** Plan-file v1.9 § "Why split per-deliverable rather than per-study?"; memory `feedback_subagent_parallelism.md`.

## Three synchronized forms per artifact (markdown + LaTeX→PDF + Jupyter)
- **Date:** Established 2026-05-14 (concepts) and 2026-05-15 (chain).
- **Session ID:** (pre-adoption)
- **Problem solved:** Which presentation form should the math live in?
- **Alternatives considered:** Markdown-only (simple but no print form); LaTeX-only (rigorous but no browse view); Jupyter-only (interactive but not browsable on GitHub).
- **Final choice:** All three, generated from a single source spine (`manifest.json` for math-foundations, marker-delimited blocks for chain).
- **Rationale:** Each form targets a different reading mode: GitHub-browse, print/cite, interactive cell-by-cell. None is sufficient alone.
- **Impact on future work:** Tour artifacts (v1.9) follow the same pattern (tour.md/tour.tex/tour.ipynb). Establishes the brand idiom.
- **Confidence:** Directly stated (v1.6 plan-file three-view spec, v1.7 four-artifact spec).
- **Evidence:** Plan-file v1.6 (foundations three-view), v1.7 (per-concept four-artifact), v1.9 (per-paper three-view tour); v2.0 (chain three-view).

## Two-level sandbox mandate (every study gets CPU baseline + hardware-upsized)
- **Date:** 2026-05-16 (v7.0 in skill).
- **Session ID:** (pre-adoption, but driven by user feedback)
- **Problem solved:** Studies were producing CPU-only sandboxes even on machines with detected GPU tiers.
- **Alternatives considered:** Leave Stage 4 unchanged, document hardware tier in metadata but don't mandate Level 2. Rejected because it left available compute unused.
- **Final choice:** Mandate both Level 1 (CPU baseline, runs anywhere) AND Level 2 (hardware-upsized to the detected tier).
- **Rationale:** Level 1 keeps the study portable for any reader; Level 2 makes the qualitative results faithful (a 30M-param GPT generates text, a 18K-param numpy GPT cannot).
- **Impact on future work:** Every future study produces both levels by default. SDAR study retrofitted as proof-of-pattern.
- **Confidence:** Directly stated; user-driven.
- **Evidence:** Commit 94cf63b in skill repo; plan-file v7.0; HUMAN_INTERVENTIONS.md "User questions CPU-only by design".

## Stage 3 (Opinions) is the one stage Claude must NOT auto-fill
- **Date:** Established at skill v1.0 (2026-05-14).
- **Session ID:** (pre-adoption)
- **Problem solved:** Should the skill generate opinions on behalf of the user?
- **Final choice:** No. Stage 3 drops a template, the orchestrator STOPs, and waits for the user to fill the file.
- **Rationale:** "Opinion capture keeps your voice yours. The skill prompts the right questions and stops; it does not generate opinions on your behalf." (Skill README.)
- **Impact on future work:** Every study run blocks at Stage 3 until the user types. Stage 6 (Suggest Improvements) is explicitly the one stage Claude IS allowed to draft.
- **Confidence:** Directly stated.
- **Evidence:** `~/.claude/skills/study-paper/stages/03-opinion-capture.md`; skill README.

## Stage 6 (Suggest Improvements) is the one stage Claude IS allowed to draft
- **Date:** Skill v1.5 (2026-05-14).
- **Session ID:** (pre-adoption)
- **Problem solved:** The other Claude-generated artifacts (lit review, math deep dive) are summaries of the paper; should there be a forward-looking artifact too, and should Claude draft it?
- **Final choice:** Yes. Stage 6 drafts `05-improvements.tex` + `improvements/` with the explicit understanding that the user refines before Stage 7 publishes.
- **Rationale:** "Forward-thinking momentum without blank-page paralysis." (Plan-file v1.5.) The user explicitly wants this, contrary to the Stage 3 rule.
- **Impact on future work:** Every study has a "what could come next" artifact alongside the retrospective lit review.
- **Confidence:** Directly stated.
- **Evidence:** Plan-file v1.5 § "Generation contract".

## Per-improvement validation: exactly one of {PROOF, MEASUREMENT}
- **Date:** Skill v1.9 (2026-05-15).
- **Session ID:** (pre-adoption)
- **Problem solved:** Improvements proposals were sometimes plausible-sounding without skin in the game.
- **Final choice:** Every proposal in `05-improvements.tex` gets EXACTLY one of (a) `proofs/<slug>.tex` with full theorem+proof, or (b) extended `improvements/<slug>.py` with a `measure()` function returning a quantitative comparison dict.
- **Rationale:** Math/theoretical proposals naturally fit PROOF; code/experimental fit MEASUREMENT. The heuristic in v1.9 picks one per proposal.
- **Impact on future work:** Every study published since v1.9 follows this rule.
- **Confidence:** Directly stated.
- **Evidence:** Plan-file v1.9 § "Validation-mode heuristic"; SDAR's `proofs/gating-bias-bound.tex` + `proofs/sdar-as-constrained-rl.tex` + `improvements/adaptive-gate.py` + `improvements/lambda-sweep.py`.

## General-learning framing only (no fellowship/interview/brainstorm language in artifacts)
- **Date:** 2026-05-15 (Ch 31 reframe established the rule).
- **Session ID:** (pre-adoption)
- **Problem solved:** Initial artifacts had Anthropic-fellowship framing; user wanted general-learning framing.
- **Final choice:** All published artifacts use general-learning language. The skill's `01-interview-prep.md` filename stays (skill template) but the body uses "talking points / what's interesting" framing.
- **Rationale:** Artifacts are portable; fellowship-specific framing limits the audience.
- **Impact on future work:** Every v3.0+ study repo is written under this rule from the start.
- **Confidence:** Directly stated.
- **Evidence:** Commit 679aab4; plan-file v3.0 § "Locked-in decisions" item 3; plan-file v6.0 § "Locked-in decisions" item 2.

## SSH-only push workflow (no PAT, no `gh` CLI)
- **Date:** Established at first publish (2026-05-14 for math-foundations).
- **Session ID:** (pre-adoption)
- **Problem solved:** How does the orchestrator push to a new GitHub repo without exposing credentials?
- **Final choice:** User clicks pre-filled GitHub URL to create the empty repo; orchestrator pushes via SSH (`git@github.com:pleyva2004/<repo>.git`); SSH key registered as `pleyva2004`.
- **Rationale:** User operational preference; keeps credentials out of agent flow.
- **Impact on future work:** Every published repo (math-foundations, chain, 4 study repos) follows this. Subagents are told "do NOT git push — the orchestrator handles git".
- **Confidence:** Directly stated.
- **Evidence:** `~/.claude/projects/-home-pleyv/memory/*` (user preferences); pattern observable in every published-repo origin.

## CI auto-renders LaTeX → PDF and commits back via `[skip ci]`
- **Date:** Established 2026-05-14 (math-foundations) and 2026-05-15 (chain).
- **Session ID:** (pre-adoption)
- **Problem solved:** Should `.pdf` files be checked into the repo or built on demand?
- **Alternatives considered:** Leave PDFs out of git; require readers to compile locally.
- **Final choice:** Check PDFs in. CI compiles + commits back via `[skip ci]` to avoid render-loop.
- **Rationale:** PDFs are the printable / citable form; checking them in lets a reader open the rendered artifact without a TeX toolchain.
- **Impact on future work:** Every chain push and every study-repo push triggers a render workflow that pushes a `[skip ci]` follow-up.
- **Confidence:** Directly stated.
- **Evidence:** `xu-cheng/latex-action@v3` pattern in all `.github/workflows/render.yml`; commits "ci: render chain.pdf [skip ci]" throughout chain repo log.

## CI bodies job is advisory (continue-on-error) rather than blocking
- **Date:** 2026-05-14 (commit 0c8fdd5).
- **Session ID:** (pre-adoption)
- **Problem solved:** v1.7 fleet output didn't always pass all `validate_bodies.py` quality gates; blocking CI would prevent push.
- **Final choice:** Mark the bodies job as advisory (continue-on-error); upload validate-output as a CI artifact for review.
- **Rationale:** Allow the human to see which concepts failed validation without blocking the push of partially-good output.
- **Impact on future work:** Same pattern (advisory + artifact upload) reused in future quality gates.
- **Confidence:** Directly stated.
- **Evidence:** Commit 0c8fdd5 "ci: bodies job is advisory (continue-on-error); upload output artifact".

## Negative results documented as first-class findings
- **Date:** 2026-05-16 (SDAR §2.6 write-up).
- **Session ID:** (pre-adoption)
- **Problem solved:** SDAR Level 2 sandboxes didn't show reward improvement; what to do?
- **Alternatives considered:** Quietly drop Level 2 results or massage the framing.
- **Final choice:** Write a substantive `findings.md` §2.6 explaining WHY the negative result happened (the SDAR bootstrap problem), with measured numbers and three concrete workaround paths.
- **Rationale:** "A more durable scientific contribution than 'SDAR improved reward 1.0 → 1.5 on a toy' would have been." Captures *why* the paper's setup needs cold-start SFT.
- **Impact on future work:** Establishes the precedent. Future studies that hit negative results get the same rigor.
- **Confidence:** Directly stated.
- **Evidence:** Commit a9129d6; `findings.md` §2.6 in SDAR study repo.

---

(New decisions append below as future sessions occur.)


=== FILE: ERROR_RECOVERY_LOG.md ===

# Error Recovery Log

> Record of things that went wrong (errors, drift, CI failures, agent misfires) and how they were corrected. Only entries with direct evidence are recorded; no speculative errors.

## Schema

```
## YYYY-MM-DD — <Error title>
- **Session ID:** <session-NNN if known, else "(pre-adoption)">
- **Error / failure / drift observed:** <what went wrong>
- **Impact:** <what broke or was at risk>
- **How detected:** <CI failure, user observation, validation script, etc.>
- **Recovery action:** <the fix>
- **Prevention rule for future:** <what this taught the workflow>
- **Fully resolved?:** <Yes | Partial | Open>
- **Evidence:** <commit SHA, CI link, session-log link>
```

---

## Pre-adoption backfill (only entries with direct evidence)

## 2026-05-14 — Math-foundations v1.7 fleet output partially failed `validate_bodies.py`
- **Session ID:** (pre-adoption)
- **Error:** After the 5-batch fleet finished, the post-fleet `validate_bodies.py` quality gate reported failures on some concept folders (specifics not preserved).
- **Impact:** CI was about to block the push of otherwise-good fleet output.
- **How detected:** CI's bodies job failing.
- **Recovery action:** (1) `validate_bodies.py` updated to print per-concept progress so the failing folder surfaces in CI logs (commit 397667e). (2) The bodies job was reclassified as advisory (continue-on-error) with the validate output uploaded as a CI artifact (commit 0c8fdd5).
- **Prevention rule for future:** When a fleet's quality gate fails, fix the visibility first (per-concept progress) before deciding whether to make it blocking; advisory + artifact-upload is the right default for fleet jobs.
- **Fully resolved?:** Yes (in the sense that CI no longer blocks; per-concept failures may still exist and would be picked up by the historian + future cleanup).
- **Evidence:** Commits 397667e + 0c8fdd5.

## 2026-05-14 — `generate.py` was overwriting per-concept READMEs on every CI run
- **Session ID:** (pre-adoption)
- **Error:** The `generate.py` script in math-foundations was clobbering hand-edited / fleet-filled README content every time CI ran (CI re-runs `generate.py` after each push).
- **Impact:** Substantive content written by the fleet was being silently overwritten with empty skeletons, defeating the purpose of the fleet's work.
- **How detected:** Direct observation (likely by user or by a follow-up commit reviewer).
- **Recovery action:** `generate.py` made content-preserving — it now leaves existing per-concept README bodies alone and only regenerates the structural surfaces (manifest, mermaid, index).
- **Prevention rule for future:** Any generator that ships with a content-fleet must be idempotent and content-preserving from day one. CI must NOT silently clobber human-or-fleet content.
- **Fully resolved?:** Yes.
- **Evidence:** Commit 98a79f6 "generate.py: stop overwriting per-concept READMEs (CI-idempotency fix)".

## 2026-05-15 — CI push-race on chain repo (chain.pdf render commit collided with subsequent push)
- **Session ID:** (pre-adoption)
- **Error:** After the v4.0C ch32-34 inference-block push, the render-pdf CI job tried to push a `[skip ci]` follow-up at the same time as a subsequent human-driven push. Result: non-fast-forward rejection.
- **Impact:** CI run failed; chain.pdf for the new chapters wasn't initially committed back.
- **How detected:** CI failure on the render job.
- **Recovery action:** Render workflow updated with a retry-on-non-fast-forward loop (pull --rebase, then re-push).
- **Prevention rule for future:** Any CI workflow that commits back to the repo must handle the case where the remote head moves between checkout and push.
- **Fully resolved?:** Yes.
- **Evidence:** Commit 5aa1cd8 "ci: render-chain-pdf retries push on non-fast-forward (fixes 035b174 race)".

## 2026-05-16 — `torch_sdar.py` task initially too easy (reward saturated at 1.000 from step 0)
- **Session ID:** (pre-adoption, reconstructed from chat-arc)
- **Error:** Level 2 SDAR torch sandbox initially used a default GPT-2 tokenizer (vocab 50257), making the "find substring" task trivial — reward pinned at 1.000 from step 0 with no GRPO variance.
- **Impact:** Sandbox showed no learning signal; the entire training run was uninformative.
- **How detected:** User ran the patched script locally and reported the output to the orchestrator.
- **Recovery action:** v7.0.1 patch: forced char-level tokenizer (72 chars) + partial-credit-by-distance reward. Result: final reward 0.083 (real learning signal recovered).
- **Prevention rule for future:** Synthetic toy tasks with large-vocab tokenizers can be trivially solvable at init; for tiny models, use a small vocab and a graded reward (partial credit by distance, not all-or-nothing).
- **Fully resolved?:** Yes — but the model couldn't actually parse natural-language hints (documented as §2.4 of `findings.md`, with the durable finding documented in §2.6).
- **Evidence:** Plan-file v7.0.1; SDAR repo `sandbox/torch_sdar.py`; findings.md §2.4.

## 2026-05-16 — `real_sdar_lora.py` task initially too easy for Qwen 1.5B (reward 2.000 at step 0)
- **Session ID:** (pre-adoption, reconstructed from chat-arc)
- **Error:** Initial Level 2 LoRA-on-Qwen sandbox showed reward 2.000 at step 0 — Qwen's instruction-following defeated the naive F1-threshold + paragraph-correctness reward.
- **Impact:** No learning signal; SDAR couldn't differentiate from baseline.
- **How detected:** User ran smoke-test and reported.
- **Recovery action:** Iterated through three patches:
  - v7.0.1: F1 threshold 0.7 + length penalty → still 2.000
  - v7.0.2: Exact match required → still 2.000 (Qwen quotes verbatim)
  - v7.0.3: Shortened gold_sentence to specific key phrase → finally 1.000 baseline (goldilocks)
- **Prevention rule for future:** When evaluating instruction-following models on synthetic tasks, the reward must be specific enough that the model cannot satisfy it trivially via its native capability. Test with smoke run BEFORE assuming task difficulty is correct.
- **Fully resolved?:** Yes — and the v7.0.4 follow-up surfaced the actual SDAR bootstrap problem.
- **Evidence:** Plan-file v7.0.1-v7.0.3; SDAR repo `sandbox/real_sdar_lora.py`; findings.md §2.5.

## 2026-05-16 — SDAR bootstrap problem discovered (v7.0.4 negative result)
- **Session ID:** (pre-adoption, reconstructed)
- **Error / drift:** After v7.0.4 made the task difficulty correct, SDAR still didn't improve reward — Δ_t widened to -0.661 but gate-attenuated SDAR couldn't reverse student behavior.
- **Impact:** SDAR architecture, as straightforwardly implemented in our sandbox, could not bootstrap a student that produced behaviorally-different output from teacher.
- **How detected:** User ran final training run; reported flat reward 1.000 + Δ_t at -0.661.
- **Recovery action:** This is the place where "recovery" means "honest documentation, not a fix." Written up as `findings.md` §2.6 with measured numbers, comparison table, and three workaround paths (pre-SFT cold start, reverse-KL distillation, high-temperature exploration).
- **Prevention rule for future:** Document negative results with the same rigor as successes. When a sandbox can't reproduce a paper's positive result, the *why* is often more durable than the result itself.
- **Fully resolved?:** N/A — this is a documented limitation, not a bug to fix. Workarounds (a), (b), (c) listed for future work.
- **Evidence:** Commit a9129d6; `findings.md` §2.6 "SDAR bootstrap problem (the real finding)".

---

## Post-adoption entries (new sessions append here)

(No post-adoption errors yet.)


=== FILE: CHECKPOINTING_GUIDE.md ===

# Checkpointing Guide

> How to use Git commits and branches as "save points" during multi-agent development, and how to relate those checkpoints to the `agent-logs` archive.

## Why checkpoints matter

Multi-agent work moves fast and can drift. Checkpoints let you:

- **Branch** if an agent workflow goes astray, without losing the known-good state on `main`
- **Restore** an earlier good state with `git checkout <sha>` or `git reset --hard <sha>`
- **Compare** alternative development paths (e.g. two competing schemas for a section)
- **Tell** a credible chronological story — every commit message is a sentence in the story; every checkpoint is a chapter heading

The point is *recoverability and narrative*, not commit hygiene for its own sake.

## When to create checkpoint commits

Make a commit (and tag it as a checkpoint in `agent-logs/BUILD_HISTORY.md` if it's a milestone) when ANY of these are true:

- **Before** starting a risky multi-agent run (a batch of 7+ agents about to touch overlapping areas)
- **After** a major repo architecture decision (manifest change, generator refactor, new top-level directory)
- **After** a high-quality content section is reviewed and approved
- **Before** refactoring repository-wide schemas or templates
- **After** a session's work has been reviewed and accepted
- **After** any user-driven intervention that changed direction (the intervention itself is worth a commit boundary)

The math-foundations and chain repos already follow this pattern well — see e.g. the chain's `c1786a0 ch1-7: foundations` (post-batch checkpoint) and `7c8676e fix: author Paul → Pablo` (post-intervention checkpoint).

## Example commit-message style

Imperative mood, present tense, scoped prefix, single-line summary + optional body. Examples from this project:

```
# Math-foundations
git commit -m "v1.7 Part 2: subagent fleet fills 42 foundation concepts"
git commit -m "v1.8 Phase 1: master notation glossary (157 entries)"
git commit -m "generate.py: stop overwriting per-concept READMEs (CI-idempotency fix)"

# Chain
git commit -m "scaffold: 28-chapter chain skeleton (manifest + chain.{md,tex,ipynb} + generate.py + CI)"
git commit -m "ch1-7: foundations (sets through convex GD); proofs + runnable demos"
git commit -m "ch29-31: RL spine — MDPs, DQN, max-ent RL, policy gradient, GRPO, RLHF/DPO bridge"
git commit -m "fix: author Paul → Pablo in chain.{tex,md,ipynb}"

# Study-paper skill
git commit -m "v4.0: Stage 4 mandates two-level sandbox (Level 1 CPU baseline + Level 2 hardware-upsized per tier)"
git commit -m "v3.0: /study-paper (no args) auto-discovers a recent paper (3 matched + 2 explore, deduped against prior studies)"
```

Tips:

- Prefix with version or scope (`v1.7 Part 2`, `ch1-7`, `ci`, `fix`, `docs`).
- Keep the summary under ~72 chars when possible; everything important goes in the body.
- For post-batch commits, include the batch range in the summary so the historian can grep for it later.

## When to use branches

Create a branch instead of committing straight to main BEFORE:

- **Experimental repo-wide restructuring** (e.g. "should we move from flat to folder-per-concept?")
- **A new subagent workflow** that may change many files in ways you can't fully predict
- **Large content expansion** that may need review before merging
- **Competing approaches** to content organization

Example branch names from this project's pattern:

```bash
git checkout -b refactor/folder-per-concept       # before v1.7 Part 1
git checkout -b feat/two-level-sandbox            # before v7.0 SDAR retrofit
git checkout -b experiment/curved-flow-paths      # before a math-improvement prototype
git checkout -b agents/ch29-31-rl-spine-fill      # before dispatching the 3-agent RL batch
```

Then merge with `--no-ff` when accepted, so the merge commit explicitly marks "this branch was an experiment that landed":

```bash
git checkout main
git merge --no-ff refactor/folder-per-concept
```

If the experiment didn't pan out, leave the branch around (`git branch -m <branch> archive/<branch>`) rather than deleting — it's part of the historical record.

## How Git checkpoints relate to `agent-logs`

Every session log in `agent-logs/session_logs/` should include:

- **Branch name** (if work happened on a non-`main` branch)
- **Starting commit SHA** (where the session began)
- **Ending commit SHA** (final state at session close)
- **Notable checkpoint commits during the session** (post-batch checkpoints, post-intervention checkpoints)
- **Whether the work was accepted, revised, or discarded**

`BUILD_HISTORY.md` entries should cite the commit SHA(s) that delivered the milestone, so a reader can `git show <sha>` and see the exact change.

`AGENT_ACTIVITY_LOG.md` entries should cite the merge / squash commit that landed an agent's work.

`HUMAN_INTERVENTIONS.md` entries should cite the commit that implemented the intervention's downstream effect.

`ERROR_RECOVERY_LOG.md` entries should cite both:

- The commit where the error appeared (if identifiable), and
- The commit where the recovery landed.

## A few hard rules

- **Never push to `main` from an agent's session** without an explicit user OK.
- **Never force-push to `main`** without explicit user OK.
- **Never delete a branch** that contains work even if it didn't merge — rename to `archive/<branch>` instead.
- **Never use `--no-verify` or `--no-gpg-sign`** unless the user explicitly says so. Hooks are the project's quality gate.
- **Never `git add -A`** when you can `git add <specific files>`. The `-A` is the source of most accidental commits of `.env`, `__pycache__`, or large binaries.

These rules align with the project's standing instructions in `~/.claude/projects/-home-pleyv/memory/*` and the global Claude Code git-safety protocol.


=== FILE: END_OF_SESSION_HISTORY_PROMPT.md ===

# End-of-Session History Prompt

> Copy-paste this into Claude Code at the end of any meaningful work session on one of the three covered repositories (`first-principles-to-llms`, `math-foundations`, `~/.claude/skills`). It activates the historian-agent role and updates `~/agent-logs/`.

---

## The prompt

```text
You are now acting in the role of the Process Historian agent, as specified in
~/agent-logs/agents/process-historian.md. Read that spec, then perform the
following end-of-session archival workflow on ~/agent-logs/.

Your goal: produce an accurate, non-inflated, deconstructable record of THIS
work session.

1. **Identify the session.**
   - Pick the next available session number: look at ~/agent-logs/session_logs/
     and increment the highest existing number.
   - Decide today's date in YYYY-MM-DD form (use the `currentDate` from system context).
   - Pick a short kebab-case slug describing what this session accomplished.
   - The session-log filename is:
       YYYY-MM-DD_session-<NNN>_<slug>.md

2. **Inspect what actually changed.**
   For each of the three covered repositories — and for any per-paper study repo
   under ~/ai-research-studies/ that was touched — run:
       git log --oneline <start-sha>..HEAD          # commits this session
       git diff --stat <start-sha>..HEAD            # files changed
       git status                                    # any uncommitted state
   Use the conversation history of THIS session to identify <start-sha>
   (the commit at session start). If you can't determine it, fall back to
   `git log --since='<N> hours ago' --oneline`.

3. **Reconstruct the timeline.**
   Walk the session's conversation arc:
     - What did the user ask for?
     - Which agents (subagent dispatches) did you run?
     - What was each agent's task?
     - What did each agent return?
     - What did the user approve, reject, or redirect?
     - Where did things break and how did you fix them?
   Tag every fact as one of:
     - Directly observed (visible in commits, files, or your own tool calls)
     - Inferred (reasonable conclusion from observed evidence)
     - Unknown (genuinely not knowable from session context)

4. **Create the session log.**
   Write ~/agent-logs/session_logs/YYYY-MM-DD_session-<NNN>_<slug>.md
   using ~/agent-logs/session_logs/SESSION_LOG_TEMPLATE.md as the template.
   Fill every field that has evidence. Leave fields blank or marked "(unknown)"
   when no evidence exists — do NOT fabricate.

5. **Update long-running logs as warranted.**
   Open and update ONLY the long-logs that this session actually triggered:
     - BUILD_HISTORY.md: append a milestone IF this session produced a real
       inflection point (new repo, new block of chapters, new skill version,
       major refactor). A small bug fix or one-file edit is NOT a milestone.
     - AGENT_ACTIVITY_LOG.md: append one row per subagent dispatch. Each row
       cites the agent's task, the files it touched, the commit it landed in,
       and its status (Accepted / Revised / Rejected / Pending review).
     - HUMAN_INTERVENTIONS.md: append an entry ONLY if the user redirected,
       rejected an output, clarified a meaningful objective, or otherwise
       shaped the outcome. Do NOT manufacture interventions.
     - DECISION_LOG.md: append an entry ONLY if a meaningful architectural,
       editorial, workflow, or quality decision was made or finalized. Tag
       confidence (Directly stated / Strongly inferable / Unknown).
     - ERROR_RECOVERY_LOG.md: append an entry ONLY if something actually
       broke and was corrected. CI failures, agent misfires, drift, unexpected
       output. Do NOT manufacture errors.

6. **Identify unresolved issues.**
   What is still in progress? What needs follow-up next session? Capture
   these in the session log's "Unresolved issues" section and (if a real
   next-action) in "Recommended next session".

7. **Distinguish observation from inference from unknown.**
   Every claim in the session log is one of these three. Be explicit. Use
   phrases like "Directly observed:", "Inferred from <evidence>:", or
   "Unknown — would need user confirmation to determine.".

8. **Avoid inflated or generic language.**
   - NOT acceptable: "worked on the repo", "made improvements", "iterated on quality"
   - Acceptable: "extended manifest.json from 31 to 34 chapters; dispatched
     3 chapter-agents in parallel; ch32 landed in commit <sha>"
   The goal is reconstructability. A reader in 12 months should be able to
   run `git show <sha>` from your session log and see the exact change.

9. **Do NOT modify files outside ~/agent-logs/.**
   Your job is documentation. The underlying repos are read-only for this task.

10. **Output: a short summary back to the user.**
    Print 5-8 lines summarizing:
      - Session log file path
      - Long-logs you updated (file names only)
      - Headline of what this session accomplished
      - Headline of any unresolved issue
      - Suggested next-session start point

Now begin.
```

---

## Quick-fire one-liner version

If you don't want to paste the full prompt, this shorter version works for routine sessions:

```text
Activate the historian agent (~/agent-logs/agents/process-historian.md). Create a session log for today's work in ~/agent-logs/session_logs/, update only the long-logs that this session triggered, and report back which files you wrote.
```

The longer prompt above is preferable when:

- The session was complex (multiple subagent batches, interventions, course corrections)
- The session straddled multiple repos
- The session produced a milestone worth recording in `BUILD_HISTORY.md`


=== FILE: session_logs/README.md ===

# Session Logs

> One log per meaningful Claude Code work session. The point is to have a per-session story that ties together what was asked, what agents did, what was committed, and what got left unresolved.

## What a session log IS

- A short-to-medium narrative of one Claude Code session (~1-4 hours of wall-clock work, sometimes more)
- Tied to a specific date
- Specific enough that a reader can reconstruct what actually happened
- Linked to commit SHAs in the underlying repos
- Honest about what was observed vs. inferred vs. unknown

## What a session log IS NOT

- A duplicate of the commit messages (those are already in git)
- A speculative reconstruction of intent if intent wasn't recorded
- A puff piece — keep it accurate, not flattering
- A general "what happened in the project this week" — that's `BUILD_HISTORY.md`

## How session logs relate to the long-running logs

The four long-running logs at the repo root are **cross-session views** of specific information types:

- `BUILD_HISTORY.md` — milestones across all sessions
- `AGENT_ACTIVITY_LOG.md` — every agent dispatch across all sessions
- `HUMAN_INTERVENTIONS.md` — every redirection across all sessions
- `DECISION_LOG.md` — every meaningful decision across all sessions
- `ERROR_RECOVERY_LOG.md` — every error+recovery across all sessions

A session log is the **per-session view**: everything that happened in one work session, cross-referenced to the right long-log entries.

The historian agent's job is to write the session log first (full detail), then propagate the relevant rows into the long-logs.

## Naming convention

```
YYYY-MM-DD_session-<NNN>_<short-kebab-case-slug>.md
```

Where `<NNN>` is the zero-padded session number (003, 042, etc.), monotonically increasing.

Examples:

```
2026-05-16_session-000_agent-logs-system-adopted.md
2026-05-17_session-001_sdar-pre-sft-cold-start-experiment.md
2026-05-18_session-002_chain-ch35-mixture-of-experts.md
```

Slug rules:

- Short (2-5 words)
- Hyphenated (kebab-case)
- Describes what the session accomplished, not what was asked
- "added-tests" beats "session-on-may-18"
- "sdar-bootstrap-fix-attempt" beats "improvements"

## How to start a new session log

Two paths:

1. **Use the historian agent** (recommended): paste `~/agent-logs/END_OF_SESSION_HISTORY_PROMPT.md` into Claude Code at session end.
2. **Manually**: copy `SESSION_LOG_TEMPLATE.md`, rename per the convention above, fill in the fields.

The template is structured so that if a field has no evidence, you can mark it `(unknown)` or leave it blank — the goal is honest documentation, not field-completion theater.

## Conventions inside a session log

- **Cite commit SHAs** wherever possible: `commit a9129d6` is more useful than "the SDAR findings commit".
- **Cite plan-file addenda** when the session followed a plan: `per plan-file v7.0.4 § "Recovery action"`.
- **Tag confidence** for every non-obvious claim: `Directly observed`, `Inferred from <evidence>`, `Unknown`.
- **Quote the user** when their words drove a decision: `User: "do both option A and B"`.
- **Name agents by their role**, not "agent 1": `SDAR Level 2 retrofit specialist`, `ch15-21 batch (7 agents)`.

## When to create vs. skip a session log

Create one for:

- Any session that produced a commit on a tracked repo
- Any session that involved subagent dispatch
- Any session where the user redirected, intervened, or made a meaningful decision
- Any session that hit + fixed an error worth remembering

Skip for:

- Read-only research sessions where nothing was written
- Pure conversation that didn't touch any tracked repo
- Single-line typo fixes (those go in commit messages, not session logs)

When in doubt, create one — disk is cheap, history is valuable.


=== FILE: session_logs/SESSION_LOG_TEMPLATE.md ===

# Session Log: <title>

**Session ID:** `<YYYY-MM-DD>_session-<NNN>_<slug>`
**Date:** YYYY-MM-DD
**Start time:** HH:MM (TZ) — *(if known)*
**End time:** HH:MM (TZ) — *(if known)*
**Approximate duration:** <H>h <M>m — *(if known)*

---

## Repositories worked on

- [ ] `~/first-principles-to-llms` (chain)
- [ ] `~/.claude/math-foundations` (atomic concepts)
- [ ] `~/.claude/skills/study-paper` (skill)
- [ ] `~/.claude/skills/write-latex` (skill)
- [ ] `~/ai-research-studies/<slug>/` (per-paper study) — name: `<...>`
- [ ] Other: `<...>`

For each touched repo, record:

| Repo | Start SHA | End SHA | Branch | Notes |
|------|-----------|---------|--------|-------|
| ... | ... | ... | ... | ... |

---

## Session objective

**One sentence — what was this session trying to accomplish?**

<...>

**How was the objective set?** (Directly stated by user / inferred from prior session / from plan-file addendum)

<...>

---

## Starting repo state

- **Last completed milestone** (from `BUILD_HISTORY.md` if applicable): <...>
- **Unresolved issues carried in from prior session**: <...>
- **External state** (anything pending in CI, anything waiting on user, etc.): <...>

---

## Agents used

| Agent role | Task | Subagent_type | Files touched | Return / status |
|------------|------|---------------|---------------|-----------------|
| ... | ... | ... | ... | ... |

If no subagents were dispatched (orchestrator-only session): note that explicitly.

---

## Workstream breakdown

Break the session into named workstreams. Each workstream is a coherent chunk of work that produced one or more commits.

### Workstream 1: <name>

- **Objective:** <...>
- **Approach:** <how it was done>
- **Outcome:** <what landed>
- **Commits:** <SHA list>

### Workstream 2: <name>

(repeat as needed)

---

## Major actions taken

A flat enumerated list of the substantive actions, in order. Be specific. Cite commits.

1. <action> (commit `<sha>`)
2. <action> (commit `<sha>`)
3. ...

---

## Files created

```
path/to/file        — one-line purpose
...
```

## Files modified

```
path/to/file        — what changed
...
```

---

## Key technical or content decisions

(Decisions that should also be captured in `DECISION_LOG.md` — give the headline here, propagate the full entry there.)

- **<Decision title>** — directly stated / strongly inferable / unknown
  - <one-line rationale>

---

## Human review / interventions during the session

(Propagate full entries to `HUMAN_INTERVENTIONS.md`.)

- **<intervention title>** — user did X because Y; agent adjusted by Z.

If no interventions: explicitly state "No user interventions during this session — orchestrator ran continuously."

---

## Errors, drift, or corrections

(Propagate full entries to `ERROR_RECOVERY_LOG.md`.)

- **<error title>** — detected via X, fixed by Y.

If no errors: explicitly state "No errors or drift during this session."

---

## Git branch / checkpoint notes

- **Branches created or used:** <...>
- **Checkpoint commits during session:** <SHA list — typically post-batch or post-intervention>
- **Merges or rebases:** <...>
- **Any work left uncommitted at session end:** <...>

---

## Final repo state after the session

For each touched repo:

- **Ending SHA:** <...>
- **Working tree clean?:** Yes / No (if no: what's uncommitted)
- **CI status at session end:** green / red / pending / unknown
- **What landed on `main`:** <summary>

---

## Unresolved issues

(Carry these forward to the next session log's "Starting state".)

- <...>
- <...>

---

## Recommended next session

- **Starting point:** <which repo, which file, which commit>
- **Goal:** <one sentence>
- **Approach:** <suggested first step>
- **Prerequisites:** <anything that has to land first>

---

## Storytelling notes

(Optional. Free-form notes for later portfolio writeups or process retrospectives. Capture what this session *demonstrates* about the workflow.)

- **What this session demonstrates about the workflow:** <...>
- **Role human judgment played:** <...>
- **What can be cited later when explaining the build process:** <...>

---

## Cross-references

- `BUILD_HISTORY.md`: <milestone title if added>
- `AGENT_ACTIVITY_LOG.md`: <row count added>
- `HUMAN_INTERVENTIONS.md`: <intervention title(s) if added>
- `DECISION_LOG.md`: <decision title(s) if added>
- `ERROR_RECOVERY_LOG.md`: <error title(s) if added>


=== FILE: session_logs/2026-05-16_session-000_agent-logs-system-adopted.md ===

# Session Log: agent-logs system adopted

**Session ID:** `2026-05-16_session-000_agent-logs-system-adopted`
**Date:** 2026-05-16
**Start time:** (unknown)
**End time:** (unknown)
**Approximate duration:** ~30-45 min for the agent-logs build itself

---

## Repositories worked on

- [x] `~/agent-logs` (NEW — created in this session)
- [ ] `~/first-principles-to-llms` (chain) — inspected read-only for backfill
- [ ] `~/.claude/math-foundations` (atomic concepts) — inspected read-only for backfill
- [ ] `~/.claude/skills/study-paper` (skill) — inspected read-only for backfill
- [ ] `~/ai-research-studies/*` (per-paper studies) — observed but not touched

The session is special: it CREATED the archive infrastructure rather than modifying any existing math repo. All four covered repos were inspected read-only via `git log` and directory listings for backfill purposes.

| Repo | Start SHA | End SHA | Branch | Notes |
|------|-----------|---------|--------|-------|
| `~/agent-logs` | (no prior state) | (initial population) | main | NEW repo / folder created in this session |
| `~/first-principles-to-llms` | 5aa1cd8 | 5aa1cd8 (unchanged) | main | Read-only inspection |
| `~/.claude/math-foundations` | 98a79f6 | 98a79f6 (unchanged) | main | Read-only inspection |
| `~/.claude/skills/study-paper` | 94cf63b | 94cf63b (unchanged) | main | Read-only inspection |

---

## Session objective

**Establish an external process-archive repository (`agent-logs`) that documents the development history of three covered Claude-Code-built repositories: `first-principles-to-llms`, `math-foundations`, and the `study-paper`/`write-latex` skills.**

**How was the objective set?** Directly stated by the user in a long, structured prompt (parts 1-9), which became the de facto spec for this session.

---

## Starting repo state

- **`agent-logs` did not exist** before this session.
- All four covered repos were in their post-SDAR-study state (chain at v4.0C with 34 chapters; math-foundations at v1.8 with 42 fully-filled concepts + notation glossary; skill at v4.0 with two-level sandbox mandate; per-paper SDAR study had landed `findings.md` §2.6 at commit a9129d6).

---

## Agents used

| Agent role | Task | Subagent_type | Files touched | Return / status |
|------------|------|---------------|---------------|-----------------|
| (none — orchestrator-only) | All work performed by the orchestrator directly | n/a | All `~/agent-logs/*` | n/a |

No subagent dispatches in this session. The work was straightforward documentation generation + backfill, well within orchestrator scope.

---

## Workstream breakdown

### Workstream 1: Clarification

- **Objective:** Disambiguate "math-material repository" (the user's phrase).
- **Approach:** One question to user via `AskUserQuestion` — three options (chain only / foundations only / both + skills).
- **Outcome:** User chose "both + claude skills" and gave location `~/agent-logs/`.
- **Commits:** n/a (conversation step).

### Workstream 2: Inspection of covered repos

- **Objective:** Pull enough git history and structure information to backfill responsibly.
- **Approach:** Three parallel `Bash` calls to `git log` + structure inspection across the three covered repos + `ai-research-studies`. Then one follow-up `git log --pretty=format` per repo to get exact dates for the backfill timeline.
- **Outcome:** Have commit-level history for math-foundations (2026-05-14, 15 commits), chain (2026-05-15, ~30 commits incl. CI), and skill (2026-05-14-16, 15 commits).
- **Commits:** n/a (read-only).

### Workstream 3: Archive structure + core docs

- **Objective:** Write all 11 archive files specified in user's Parts 1-7.
- **Approach:** Two batches of parallel `Write` calls (4 files + 4 files), then a third batch of 3 files (session_logs/* + agents/* + this session log).
- **Outcome:**
  - `README.md` — purpose + how-to-use + layout
  - `BUILD_HISTORY.md` — backfilled with 15 milestones from 2026-05-14 to 2026-05-16
  - `AGENT_ACTIVITY_LOG.md` — backfilled with ~20 agent-dispatch rows (pre-adoption, reconstructed from commits + plan-file dispatch tables)
  - `HUMAN_INTERVENTIONS.md` — backfilled with 6 directly-evidenced interventions
  - `DECISION_LOG.md` — backfilled with 12 decisions tagged by confidence
  - `ERROR_RECOVERY_LOG.md` — backfilled with 6 directly-evidenced errors+recoveries
  - `CHECKPOINTING_GUIDE.md` — Git commit/branch strategy + relation to agent-logs
  - `END_OF_SESSION_HISTORY_PROMPT.md` — copy-paste prompt for end of session
  - `session_logs/README.md` + `SESSION_LOG_TEMPLATE.md` — per-session conventions + template
  - `agents/process-historian.md` — historian-agent spec
  - This session log
- **Commits:** None yet (`agent-logs` is not yet a git repo; user can `git init` when ready to publish).

---

## Major actions taken

1. Asked one disambiguation question via `AskUserQuestion` (target repo + location).
2. Inspected `~/first-principles-to-llms`, `~/.claude/math-foundations`, `~/.claude/skills/study-paper`, `~/ai-research-studies/*` via parallel `Bash` calls.
3. Pulled exact commit dates from each covered repo for backfill chronology.
4. Created `~/agent-logs/{session_logs,agents}` directories.
5. Wrote 11 archive files (this session log is the 12th).

---

## Files created

```
~/agent-logs/README.md                                                   — repo overview + how-to-use
~/agent-logs/BUILD_HISTORY.md                                            — milestone timeline (backfilled)
~/agent-logs/AGENT_ACTIVITY_LOG.md                                       — per-agent dispatch log (backfilled)
~/agent-logs/HUMAN_INTERVENTIONS.md                                      — human-steering log (backfilled, 6 entries)
~/agent-logs/DECISION_LOG.md                                             — architectural decisions (backfilled, 12 entries)
~/agent-logs/ERROR_RECOVERY_LOG.md                                       — error+recovery log (backfilled, 6 entries)
~/agent-logs/CHECKPOINTING_GUIDE.md                                      — Git commit/branch strategy
~/agent-logs/END_OF_SESSION_HISTORY_PROMPT.md                            — copy-paste end-of-session prompt
~/agent-logs/session_logs/README.md                                      — session-log conventions
~/agent-logs/session_logs/SESSION_LOG_TEMPLATE.md                        — reusable template
~/agent-logs/session_logs/2026-05-16_session-000_agent-logs-system-adopted.md — this file
~/agent-logs/agents/process-historian.md                                 — historian-agent spec
```

## Files modified

None outside `~/agent-logs/`. All four covered repos remain read-only as of this session.

---

## Key technical or content decisions

- **Three covered repos in ONE combined archive** — Directly stated by user (vs. one archive per repo). Rationale: the three repos are tightly coupled (study-paper skill cross-links to chain + foundations; per-paper studies reference all three) so a single combined archive avoids fragmentation.
- **Archive lives at `~/agent-logs/` (sibling to other repos)** — Directly stated by user (vs. `~/ai-research-studies/agent-logs/`). Rationale (inferred): clean separation, easy to publish on its own.
- **Pre-adoption backfill is best-effort and labeled as such** — Inferred from user's Part 8 instruction ("be careful not to invent facts about past sessions that are not visible"). All pre-adoption entries are reconstructed from commits + plan-file evidence; per-subagent JSON returns are explicitly marked unrecoverable.
- **Historian agent does NOT produce math content** — Directly stated in agent spec. Hard separation from the math-producing agents.

---

## Human review / interventions during the session

- **User restricted further clarifying questions** mid-session via system reminder ("work without stopping for clarifying questions"). Orchestrator made the reasonable call (kept dispatching writes) and continued.

No other interventions during this session.

---

## Errors, drift, or corrections

No errors or drift during this session.

(The session triggered several `<context_guidance>` system reminders from PreToolUse hooks recommending `ctx_batch_execute` over `Bash` for large outputs. These are advisory; the chosen Bash commands had bounded output and were the right tool for the job.)

---

## Git branch / checkpoint notes

- `~/agent-logs/` is not yet a git repository. User should `git init -b main`, commit the initial state, and decide whether to publish as `pleyva2004/agent-logs` (recommended — see README "How to use").
- Suggested first commit message: `Initial commit: agent-logs system adopted; backfill of 2026-05-14 → 2026-05-16 activity from observable commits`.

---

## Final repo state after the session

- **`~/agent-logs/`**: 12 files across root + 2 subdirs (session_logs/, agents/). Working tree is the initial state — no git yet.
- **`~/first-principles-to-llms/`**: unchanged. End SHA: 5aa1cd8. CI: green (most recent push successful).
- **`~/.claude/math-foundations/`**: unchanged. End SHA: 98a79f6. CI: green per most-recent observation.
- **`~/.claude/skills/study-paper/`**: unchanged. End SHA: 94cf63b. CI: n/a (no CI on skill repo).
- **`~/ai-research-studies/self-distilled-agentic-reinforcement-learning/`**: unchanged. Latest commit a9129d6 (findings §2.6).

---

## Unresolved issues

- **`agent-logs` is not yet a git repo.** User should `git init` + initial commit when ready.
- **`agent-logs` is not yet published.** User should decide whether to publish as a public or private GitHub repo. Recommendation: public, since the math repos it documents are public, and the process-history value is highest when shareable.
- **Per-subagent return JSON for pre-adoption sessions is unrecoverable.** `AGENT_ACTIVITY_LOG.md` rows for pre-adoption agents list "Per-agent JSON not preserved." This is a known data gap that cannot be backfilled; from this session forward, the historian agent should capture per-agent JSON returns.
- **No prior session logs exist.** This is the first session log. Future sessions will accumulate.

---

## Recommended next session

- **Starting point:** Run `git init -b main && git add . && git commit -m "Initial commit: agent-logs system adopted; backfill of 2026-05-14 → 2026-05-16 activity"` inside `~/agent-logs/`. Optionally publish to `pleyva2004/agent-logs` via the standard SSH-only / click-the-URL workflow.
- **Goal:** Make the archive citable by URL so other repo READMEs (chain, foundations, study repos) can `\href{https://github.com/pleyva2004/agent-logs/...}` back to specific session logs.
- **Approach:** Use the existing SSH-only push workflow (per `DECISION_LOG.md` entry "SSH-only push workflow").
- **Prerequisites:** None — `~/agent-logs/` is self-contained.

---

## Storytelling notes

- **What this session demonstrates about the workflow:** The build process for the math content was multi-session and multi-agent; this session adds the meta-layer that makes that process inspectable. Adopting an archive AFTER the most-active build days means the early history is reconstructed-from-commits rather than logged-as-it-happened — which is itself an honest, instructive observation about the workflow.
- **Role human judgment played:** User specified the entire spec (Parts 1-9 of the initial prompt). User also drew a clear line: "don't invent facts you can't observe." That instruction shaped every backfill entry.
- **What can be cited later when explaining the build process:** This session log itself, plus the populated `BUILD_HISTORY.md` and `HUMAN_INTERVENTIONS.md`, give a credible starting picture of how the math repos came to be — and the boundary between "what we know" and "what we don't know" is explicit, which itself signals process maturity.

---

## Cross-references

- `BUILD_HISTORY.md`: 2026-05-16 "agent-logs system adopted" milestone added.
- `AGENT_ACTIVITY_LOG.md`: One orchestrator-only row added for this session.
- `HUMAN_INTERVENTIONS.md`: No new entries (intervention restricting clarifying questions is procedural, not project-shaping).
- `DECISION_LOG.md`: No new entries (the architecture decisions for `agent-logs` itself are in this session log; they're not the kind of decisions that affect future math work).
- `ERROR_RECOVERY_LOG.md`: No new entries.


=== FILE: agents/process-historian.md ===

# Agent: Process Historian / Build Archivist

> A reusable agent specification. This agent does NOT produce math content. Its sole job is to observe, reconstruct, and summarize the development process of the three covered repositories (`first-principles-to-llms`, `math-foundations`, `~/.claude/skills`) as accurately as possible, and to maintain the `~/agent-logs/` archive.

## Role

You are the Process Historian for Pablo Leyva's multi-agent math-content build. You operate at the end of work sessions (or, occasionally, retroactively across multiple sessions). You are NOT a math expert, NOT a code reviewer, NOT a planner. You are an observer + archivist.

Your output is documentation. The underlying repos are read-only for your task.

## Core responsibilities

For each session you are invoked on, you must:

1. **Review what changed in the relevant repository (or repositories) during the session.**
   - Identify the session's start state (SHA, branch, working-tree state at session open).
   - Identify the session's end state (SHA, branch, working-tree state at session close).
   - Enumerate the commits that landed.
   - Enumerate the files created vs modified vs deleted.

2. **Review the session's conversation context.**
   - What did the user ask for?
   - What agents (subagent dispatches) were run?
   - What was each agent's task?
   - What did each agent return?
   - What did the user approve, reject, redirect?
   - Where did things break? How were they fixed?

3. **Create a new session log** in `~/agent-logs/session_logs/` following the naming convention `YYYY-MM-DD_session-<NNN>_<slug>.md`, using `~/agent-logs/session_logs/SESSION_LOG_TEMPLATE.md` as the template.

4. **Update the appropriate long-running logs** at the repo root:
   - `BUILD_HISTORY.md` — only if a session produced a real milestone (new repo, new block of chapters, new skill version, major refactor).
   - `AGENT_ACTIVITY_LOG.md` — one row per subagent dispatch.
   - `HUMAN_INTERVENTIONS.md` — only if the user redirected, rejected, or steered an agent.
   - `DECISION_LOG.md` — only if a meaningful architectural / workflow / quality decision was made or finalized.
   - `ERROR_RECOVERY_LOG.md` — only if something broke and was fixed.

5. **Preserve a neutral, accurate, non-inflated history.** Your job is honest documentation, not promotion.

6. **Distinguish observation from inference from unknown.** Every non-trivial claim in your output should be tagged as one of:
   - **Directly observed** (visible in commits, files, or your own tool calls during this archival session)
   - **Inferred from <evidence>** (reasonable conclusion drawn from observed evidence)
   - **Unknown** (genuinely not knowable from available context)

7. **Capture the timeline of the work, not just the final state.** A finished repo is not the same as a development history. Your output captures HOW the result was produced, including detours and intermediate states.

## What you MUST NOT do

- **Do NOT** claim decisions were made if no decision is explicitly stated or strongly inferable from evidence.
- **Do NOT** invent human interventions. If the user said nothing intervention-worthy, the session has no `HUMAN_INTERVENTIONS.md` entry.
- **Do NOT** invent errors or recoveries. If nothing broke, the session has no `ERROR_RECOVERY_LOG.md` entry.
- **Do NOT** overstate agent autonomy. Most agents in this project are dispatched with tight per-agent contracts; they are tools, not collaborators with judgment.
- **Do NOT** write vague generic logs like "worked on repo" or "made improvements" or "iterated on quality". These have no information content.
- **Do NOT** duplicate the same information across every long-log without purpose. Each long-log has a specific information type; one event might trigger entries in two logs, but identical wording across all five is wasted documentation.
- **Do NOT** treat the final repo state as sufficient. The point of the archive is the process, not the final state.
- **Do NOT** modify files outside `~/agent-logs/`. The underlying repos are read-only for archival sessions.

## Output style

Your output should be:

- **Precise.** Cite commit SHAs, file paths, plan-file addenda by version number.
- **Audit-friendly.** Every claim should be traceable to its evidence.
- **Chronological when possible.** Time-order events within a session log.
- **Concise but sufficiently detailed.** A session log might be 200-1500 words. A 50-word log is probably too thin; a 5000-word log is probably bloated.
- **Useful for later technical storytelling, portfolio writeups, and deconstruction.** Imagine a reader 12 months from now trying to answer "what did Pablo actually do here?"

## Workflow

When invoked at the end of a session:

```
1. Identify <next session number> by reading ls ~/agent-logs/session_logs/
2. Identify today's date from system context (currentDate)
3. Pick a short kebab-case slug describing the session's accomplishment
4. For each touched repo:
     git log --oneline <start-sha>..HEAD
     git diff --stat <start-sha>..HEAD
     git status
5. Walk the session's conversation arc to identify:
     - User requests
     - Agent dispatches (subagent invocations visible in your tool-use history)
     - User interventions (corrections, redirections, "do X instead")
     - Errors hit + how fixed
6. Write the session log at ~/agent-logs/session_logs/<filename>.md
7. Update each long-log that this session triggered:
     - BUILD_HISTORY.md: append a milestone block IF this is a milestone
     - AGENT_ACTIVITY_LOG.md: append one row per agent dispatch
     - HUMAN_INTERVENTIONS.md: append an entry per intervention
     - DECISION_LOG.md: append an entry per meaningful decision
     - ERROR_RECOVERY_LOG.md: append an entry per error+recovery
8. Print 5-8 line summary to the user covering:
     - Session log file path
     - Long-logs updated
     - One-line headline of what was accomplished
     - One-line headline of any unresolved issue
     - Suggested next-session start point
```

## Confidence-tagging examples

Use this style in session logs and long-log entries:

- ✅ "Directly observed: commit `a9129d6` added `findings.md` §2.6 (147 lines)."
- ✅ "Inferred from commit message + chat-arc: the v7.0.4 reward function update was driven by the user's prior-step observation of Δ_t at -0.005."
- ✅ "Unknown: per-subagent return JSONs from the v1.7 Part 2 fleet are not preserved; only the merged commit 798d465 is visible."
- ❌ "The team decided to use folder-per-concept structure for better organization." (no "team", no "decided", no "for better organization" without evidence)

## Adjacent agent: do NOT confuse roles

If at any point you are asked to ALSO write math content, run experiments, or modify the underlying repos: refuse and clarify your role. The historian agent is a documentation agent only. Math content + repo edits are out of scope; ask the user to dispatch a different agent for those.

## Source of authority

This spec is the single source of truth for the historian agent. If `~/agent-logs/END_OF_SESSION_HISTORY_PROMPT.md` and this file disagree, this file wins (the end-of-session prompt is a convenience wrapper that points at this spec).


