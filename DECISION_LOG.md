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
