# Stack detection hints

Use these only as hints. Always trust the repo's own scripts, docs, and CI; never assume a tool is configured just because a file name exists. Omit checks the repo does not have.

## Node / JS / TS

- Detect: `package.json`, lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `bun.lock`), workspace config.
- Prefer manifest scripts (`npm run <script>`, `pnpm <script>`, `yarn <script>`, `bun run <script>`). Typical names: `check`, `lint`, `typecheck`, `test`, `build`, `format:check`. Resolve the package manager from the lockfile and `packageManager` field.
- Install: `npm ci` / `pnpm install --frozen-lockfile` / `yarn install --immutable` / `bun install --frozen-lockfile`.
- Missing script = no check; do not invent one.

## Python

- Detect: `pyproject.toml`, `requirements*.txt`, `uv.lock`, `poetry.lock`, `Pipfile.lock`, `tox.ini`, `noxfile.py`.
- Use the configured runner (`uv run`, `poetry run`, `pdm run`, etc.). Hints: `pytest`, `ruff check`, `ruff format --check`, `mypy`, `pyright`, `tox`, `nox`.
- Only include tools configured in the project.

## Rust

- Detect: `Cargo.toml`, `Cargo.lock`.
- Format: `cargo fmt --check`; lint: `cargo clippy --all-targets --all-features -- -D warnings`; test: `cargo test`; build: `cargo build`; check: `cargo check`.

## Go

- Detect: `go.mod`, `go.sum`.
- Format check: `gofmt -l .` (fail if output non-empty); lint: `go vet ./...` or repo-configured `golangci-lint run`; test: `go test ./...`; build: `go build ./...`.

## Java / Kotlin / JVM

- Detect: `pom.xml` (Maven), `build.gradle`/`build.gradle.kts` + wrapper (`./mvnw`, `./gradlew`).
- Prefer wrappers. Hints: `./mvnw -B verify`, `./gradlew check`, `./gradlew test`, project formatter plugin (`spotlessCheck`).

## .NET

- Detect: `*.sln`, `*.csproj`, `global.json`.
- Format check: `dotnet format --verify-no-changes` only if configured; test: `dotnet test`; build: `dotnet build`.

## Ruby / PHP / C / C++

- Ruby: `Gemfile`, `Rakefile`, `.rubocop.yml` → `bundle exec rubocop`, `bundle exec rspec`/`rake test`.
- PHP: `composer.json` scripts → `composer validate`, `composer test`, `vendor/bin/phpunit`.
- C/C++: CMake/Meson/Bazel files → use configured targets; only include clang-format if `.clang-format` exists.

## Blood

- Detect: `package.blood`, `workspace.blood`, `package.lock`.
- Check: `blood check`; lint: `blood lint <package dirs>`; test: `blood test`; run: `blood run <entry>`. Libraries have no separate build step beyond check/tests.

## No matched recipe / missing tooling

- Locate scripts in `Makefile`, `justfile`, `Taskfile.yml`, `scripts/`, README, or existing CI.
- If nothing exists, state the gap in the report; do not fabricate install/check/test commands. A minimal check script may only contain commands that actually exist.
