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
