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
