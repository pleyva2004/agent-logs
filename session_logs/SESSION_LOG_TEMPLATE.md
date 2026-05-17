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
