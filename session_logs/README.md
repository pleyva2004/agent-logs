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
