---
name: Solo Repo Bootstrap
description: Audit any repository and set up a lightweight, stack-agnostic solo-maintainer workflow — AGENTS.md, REVIEW.md, CONTRIBUTING.md, PR/issue templates, a unified check command, and minimal CI. Use when initializing a new project or standardizing/updating an existing repo's agent workflow.
---

# Solo Repo Bootstrap

Configure a repository's collaboration files without adding process weight. Works for any tech stack; every concrete command and path must come from the audited repository, never from assumptions.

## Modes

- **init**: new/empty repo. Audit what exists, then create the missing files.
- **update**: existing repo. Audit first, merge into existing docs, keep user edits and repo-specific rules.
- **audit**: read-only. Report findings and proposed changes without writing files.

If the user does not say which mode, infer from the repo: missing workflow files → init-ish, existing ones → update. Default to not committing, pushing, or changing remote settings unless explicitly asked.

## Read these first

- `references/audit-checklist.md` — what to inspect before writing anything.
- `references/workflow-policy.md` — the lightweight workflow and risk tiers to encode.
- `references/stack-recipes.md` — stack detection hints (examples only; verify against the repo).

Templates live in `templates/`; copy and adapt them, then delete unused placeholder lines and comments. Review command templates (`review-prompt.md.tmpl`, `opencode-review.md.tmpl`, `claude-review.md.tmpl`) are optional conveniences; `REVIEW.md` remains the source of truth.

## Process

1. **Audit read-only.** Follow `references/audit-checklist.md`. Note the current `git status`; never overwrite, revert, or commit user changes. Detect whether `AGENTS.md` and/or `CLAUDE.md` exists and which is canonical (prefer `AGENTS.md`; if only `CLAUDE.md` exists, update that instead of creating a conflicting duplicate).
2. **Detect real commands.** Only use install/format/lint/typecheck/test/build/run commands that exist in the repo (manifest scripts, Makefile/justfile, task runner, lockfile-aware package manager, existing CI). Verify cheaply where safe (for example `--help`/`--list`). Never guess or invent commands. If a check is absent, record the gap instead of fabricating it.
3. **Create or merge files.** Keep docs in the repository's existing documentation language and keep them short. Required outputs when applicable:
   - `AGENTS.md` (or existing `CLAUDE.md`): project map, real commands, conventions/non-goals, lightweight workflow, risk tiers with this repo's real high-risk paths, Done definition.
   - `REVIEW.md`: code review rules from `templates/REVIEW.md.tmpl`; keep the review contract unchanged and replace high-risk paths with real repo paths.
   - `.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/task.yml` if the repo uses GitHub.
   - `CONTRIBUTING.md` for external contributors.
   - Unified check entry: prefer an existing entry point (existing `make check`, `just check`, `package.json` script such as `npm run check`, `tox`, task runner, etc.). If none exists, add a minimal script such as `scripts/check.sh` that chains only real checks. Name it in `AGENTS.md` and `CONTRIBUTING.md`.
   - CI: if existing CI already runs tests/lint/build, keep it and only fill gaps. If none exists, add a minimal workflow (see template) triggered by pull requests and pushes to the default branch, with minimal permissions and cancellation of superseded runs. Use official actions; pin third-party actions to a commit SHA.
4. **Validate.** Parse every YAML file you created/changed if a parser is available. Run the unified check command; if it fails only because a toolchain is missing, report the exact failure instead of claiming success. Check `git status`/diff to confirm only intended files changed.
5. **Optional review command (ask once, non-blocking).** After the main files are done, detect the repo's agent tooling (`.opencode/`, `.claude/`, etc.). If a tool-specific review command already exists (for example `.opencode/commands/review.md`), leave it untouched. Otherwise ask one optional question at the end: whether to create a `/review` command — for detected tooling, a portable review prompt (`review-prompt.md`), or skip. Do not block bootstrap waiting for an answer; if skipped/unspecified/non-interactive, skip it and mention it in the report. Tool-specific wrappers use `templates/opencode-review.md.tmpl` / `templates/claude-review.md.tmpl`; anything else gets `templates/review-prompt.md.tmpl` (usually `review-prompt.md`). Every wrapper only tells the agent to read `AGENTS.md` and `REVIEW.md` and run the diff; never duplicate the review rules.
6. **Report.** List files created/updated, the unified check command and its real result, repo-specific high-risk paths, any optional review command added/skipped, and manual GitHub settings the user must apply (branch protection, security features, release/tag flow). State assumptions and remaining gaps.

Ask at most one key question during the audit, only when the repo cannot answer something important; otherwise make the smallest reasonable assumption and list it in the report. The optional review-command choice in step 5 is a separate setup preference and never blocks completion.

## Hard rules

- Preserve existing user changes, existing conventions, and existing CI that already covers a check.
- Do not introduce new dependencies, frameworks, or heavy tooling to satisfy the workflow.
- Do not configure "require 1 approval" branch protection for a solo maintainer (GitHub does not allow self-approval); require PR/CI only where it adds value.
- Do not invent security contacts or create `SECURITY.md` with fake channels; recommend GitHub private vulnerability reporting if it is missing.
- The code review rules in `REVIEW.md` stay strict and unchanged in substance; keep `REVIEW.md` specific to real paths and repo language.
- Default workflow is lightweight: low/medium solo changes may go straight to the default branch after the unified check and a local review; issues are optional backlog; PRs are for high-risk changes and external contributors.
- Do not commit, push, open PRs/issues, or change GitHub settings unless the user explicitly asks.
