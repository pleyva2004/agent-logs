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
