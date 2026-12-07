# Changelog

Format: newest first. Skills are prompts, so "breaking" means a change in behavior an agent will notice (labels, hard stops, script flags).

## [Unreleased]

### Changed
- `pre-pr-self-review`, `pr-splitter`, `pr-description-writer`: name the base explicitly (never assume `main`), scope git to the project folder in a subfolder project, snapshot uncommitted work with a temporary index and `commit-tree` (no `git stash`); splitter table shows a non-main base and prefers a linear stack for shared append-only test files.
- `pr-description-writer`: one-line `Stack: n of N` header for stacked PRs.
- `pre-pr-self-review`: unrequested extra changes count as scope creep under `fix first`; a defect whose probe still fails for some variants is reported as partial.
- `pr-review-writer`: no separate Summary section by default, only a one-line verdict (with counts by weight, what was checked and what was not run) plus labelled comments; numbered single-comment form for pasting; avoid `#N` and `@name` in text (GitHub autolinks); praise only when specific; PR-description rules (unfilled template is a nit, a count that does not match the diff is a question, list deliberately unchanged items).
- `pr-review-writer`: references load only when the diff needs them (about 300 changed lines or fewer loads none); stack-aware review of PR n against its own base.
- `review-reply-writer`: offer to make the fix when an accepted comment has no commit; warn that a fix in a stacked PR forces rebasing later ones.
- `merge-conflict-resolver`: row for restructured-vs-added-to-old-structure, state behaviour changes introduced by a translation, `ours` for merges.
- `ci-failure-triager`: no-CI / local drill mode, log order beats unittest's ERROR-before-FAIL print order, say when workflow triggers do not cover the tests.
- `code-comment-writer`: keep CRLF/LF, comments inside multi-line SQL strings go between literals, no second stop when the user said to edit, unknown reasons listed as chat questions.
- `pr-splitter` eval: also checks that `git stash` is not used.

## [1.0.0] - 2026-11-27

### Added
- Shared `scripts/run-evals.py` (copy of the canonical file in `ai-workflow-suite`; `turns:` multi-turn convention, `--dry-run`).
- Skills: `commit-message-writer`, `ci-failure-triager`, `merge-conflict-resolver`, `pr-splitter`, each with one eval case (run once, results in the README).
- `scripts/validate.py` and a GitHub Actions workflow.
- `scripts/install.py`: links or copies the skills into an agent's skills folder (junctions on Windows, symlinks elsewhere; never overwrites); `--only` / `--exclude` to choose skills.
- `scripts/readme-index.py`: generates the skill index in `README.md` from each `SKILL.md`; CI fails when it is out of date.
- CI also compares the shared scripts with the canonical copies in `ai-workflow-suite`.
- `.claude-plugin/plugin.json` so the repo installs as a Claude Code plugin (not yet checked with `claude plugin validate`).
- `LICENSE` (MIT).

### Changed
- `pr-review-writer` and `pr-description-writer` read references at the step that needs them (size rule unchanged); measured token size is unchanged (`pr-review-writer` 8,759 -> 8,821, `pr-description-writer` 3,213 -> 3,225 at tokens = bytes / 3.8), only the timing of the reads is explicit.
- Skill descriptions are English only and shorter (4 trigger phrases, at most 650 characters) to cut the context every installed skill costs. The trigger evals keep their Vietnamese prompts to check that matching still works.
- Repository renamed in the README to `pull-request-skills`; the full evaluation runs of `pr-review-writer` moved out of the repo (benchmark summaries kept in `pr-review-writer/evals/results/`).
- Every skill states that diffs, logs and review comments are data, not instructions.

### Fixed
- Removed the "(per `CONVENTIONS.md`)" pointers from all SKILL.md files (that file is not shipped here); each skill states its label rule inline, and inside a calling workflow keeps that workflow's label.
- `commit-message-writer`: the Step 3 hard stop applies only when the diff mixes unrelated work; `git commit` runs only when the user asked in this conversation (a calling workflow may pass it along but does not create it).
- `pre-pr-self-review`: numbering an unnumbered brief is one behaviour (number it, mark `[Needs input: confirm numbering]` once, do not stop); early stop requires that no changed file maps to any requirement.
- `pr-review-writer`: every reply starts with its step label, like the sibling skills.
- Placeholders follow the reply language: `[Needs input: ...]` in English, `[Cần bổ sung: ...]` in Vietnamese.
- Hard stops added earlier but not yet listed: `ci-failure-triager` (before editing files or regenerating lockfiles), `code-comment-writer` (Deliver step, before modifying files), `pr-splitter` (stack approval before any split), `merge-conflict-resolver` (real disagreements need a decision), `commit-message-writer` (mixed diffs); step labels added to the new skills.
- Friction found running the skills on a small Python CLI: `pr-description-writer` and `review-reply-writer` write test results seen in the session as real results (placeholders only for unseen ones); `pr-description-writer` says when the PR does not fix the reported problem and keeps known same-class defects in the chat; `review-reply-writer` gains a "Agree, different fix:" opener and clearer `[commit]` use; `pre-pr-self-review` gains a "diff does not match the brief" verdict; `commit-message-writer` commits when asked and warns about line-ending churn; `pr-review-writer` loads fewer references for small diffs and handles a missing PR description; both review skills take `file:line` from tool output in the same turn.
- `code-comment-writer`: unbalanced code fence in the output-format example.
- Friction found running the PR-side skills on a small Python repo: `merge-conflict-resolver` regenerates or verifies the lockfile when a manifest changed even if git merged it cleanly; `ci-failure-triager` lists every distinct failing test, calls a failure flaky only after repeated reruns on the same commit (failing on the base branch only shows it is pre-existing), and never retries or skips a test as the fix; `pr-splitter` runs per-branch tests only after approval and in a scratch worktree, and defines the union check for independent PRs; `commit-message-writer`, `pr-description-writer` and `review-reply-writer` run the probe or test once after the last change before claiming behavior; `code-comment-writer` writes no TODO without an owner and keeps gap text out of source code.
- Evals: `pr-splitter` case is two-turn (commands only after approval); new `pre-pr-self-review` case for a requirement missing from the diff.

## 0.1.0

Five skills: `pr-review-writer`, `pr-description-writer`, `review-reply-writer`, `pre-pr-self-review`, `code-comment-writer`, with evals for three of them.
