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
