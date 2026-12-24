# Audit checklist

Run read-only before touching files.

## Repository state

- `git status`, current branch, default branch (`origin/HEAD` or remote default), recent commits.
- Remotes (read-only). Note existing uncommitted/untracked user work; never overwrite or stage it.
- Workspace layout, monorepo/workspace manifests, generated/ignored directories (`.gitignore`), build output dirs.

## Existing workflow assets

- `AGENTS.md`, `CLAUDE.md`, `README.md`, `REVIEW.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`.
- `.github/` (workflows, PR template, issue templates), or equivalent CI config for other hosts.
- Existing check entry points: `Makefile`, `justfile`, `package.json` scripts, `pyproject.toml`/`tox.ini`, `Cargo.toml`, `go.mod`, task runners, scripts in `scripts/`.

## Stack and real commands

- Language(s), package manager, lockfile(s), runtime/toolchain version pins.
- Find real commands for: install dependencies, format check, lint, typecheck, test, build, run, package/release. Prefer commands already referenced in docs, CI, or manifest scripts.
- Verify safely where cheap (for example `--help`, `--list`, `test --list`). Do not install missing toolchains or guess commands.
- Note missing checks explicitly (for example no formatter configured) as gaps.

## Conventions and risk

- Existing documentation and comment language; follow it for new docs.
- Code conventions, generated files, vendored code, sensitive paths.
- Public API/schema/serialization files, auth/crypto/payment code, DB migrations, CI/release workflows, manifests and lockfiles, build scripts — map these to real repo paths for `REVIEW.md` high-risk paths.
- Existing CI triggers, checks, and gaps (for example tests only, missing lint).
