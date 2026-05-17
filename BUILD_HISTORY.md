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
