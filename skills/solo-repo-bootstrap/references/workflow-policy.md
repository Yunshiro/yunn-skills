# Lightweight workflow policy

Encode this in `AGENTS.md` (and adapt `CONTRIBUTING.md` for external contributors). Keep it short.

## Default solo-maintainer flow

Most changes are handled in one task:

1. User states an idea or bug.
2. Agent makes the change and adds/updates tests.
3. Run the unified check command locally.
4. Run the review rules in `REVIEW.md` (local review; the review rules themselves do not change).
5. Commit and push to the default branch.

No Issue, branch, or PR is required for low/medium solo changes. Issues are optional backlog notes for ideas spanning multiple sessions; reference them when useful (`Refs #N`), don't require closing one in every commit.

## High-risk flow

Changes that touch high-risk paths (listed in `REVIEW.md` with real repo paths) use:

1. Short-lived branch.
2. Local unified check.
3. PR with verification evidence, risk level, and rollback plan; CI must pass.
4. Fresh-context adversarial review (a new agent/session trying to break the change).
5. Pre-release before a final release; confirm rollback (usually revert the PR).

For a solo maintainer, do not require 1 approval (GitHub rejects self-approval). Add required reviewers only when a second maintainer exists.

## External contributors

- Open an Issue first for features/large changes; one PR does one thing; no unrelated refactors.
- Run the unified check and paste evidence in the PR.
- State risk level and rollback.
- AI-generated code is allowed, but the submitter is responsible for understanding it.
- Security reports go through a private channel (`SECURITY.md` if present; never invent contact details).
- Every external PR gets human review; AI approval is not human approval.

## Risk tiers

| Risk | Examples (adapt paths to repo) | Gate |
|---|---|---|
| Low | Docs, comments, tests, examples, behavior-preserving cleanup | Unified check passes |
| Medium | Normal features, bug fixes, small dependency updates | Check + review rules + self-review of diff |
| High | CI/release workflows, manifests/lockfiles, auth/crypto, DB migrations, public API/schema/serialization formats | Check + PR + CI + fresh-context review + pre-release + rollback |

## Releases

- User-visible changes are summarized in `CHANGELOG.md` at release time.
- Release via tag + GitHub Release (if the repo uses GitHub); high-risk changes pre-release first.
- Bump manifests and refresh lockfiles if manifests change.

## Done definition

No task is done without evidence:

- Verification command(s) run and actual result reported (pass, or exact failure and why it is environmental).
- Tests added/updated for behavior changes; bug fixes include a failing regression test.
- Scope matches the request; no unrelated files changed.
- Docs/changelog updated when behavior or usage changes.

## Code review rules (keep unchanged in substance)

`REVIEW.md` is the single source of truth for all agent tools.

- The `/review` command (or portable `review-prompt.md`) is an optional thin wrapper that points the agent at `AGENTS.md`, `REVIEW.md`, and the diff. It must not duplicate or soften the rules in `REVIEW.md`.
- Tool-agnostic prompt: `templates/review-prompt.md.tmpl`; tool-specific wrappers: `templates/opencode-review.md.tmpl`, `templates/claude-review.md.tmpl`. Only create a wrapper when the user wants one and the tool is known/detected; otherwise skip and mention it. Never overwrite an existing review command; update it only if asked.

- Only report issues affecting behavior, data, API compatibility, security, or correctness of docs/examples.
- Do not report formatting, naming, style, dead code, or anything covered by linters.
- Each finding includes `file:line`, a concrete failure scenario (ideally a failing test), and whether it is pre-existing.
- At most 2 nits. Skip generated files, lockfiles, vendor/dist/build output; only flag a lockfile if stale relative to manifests.
- List the repo's real high-risk paths.
- End with severity counts; if none, write `No issues`.
