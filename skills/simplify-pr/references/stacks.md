# Language and framework notes

Read only the sections for languages in the diff. Project config and CI always take precedence over these defaults.

## Python

- **Config:** `pyproject.toml`, `ruff.toml`, `setup.cfg`, `tox.ini`, `noxfile.py`.
- **Checks:** `ruff format`, `ruff check` (or `black`/`flake8`/`isort` if the project uses them), `ty`, `mypy` or `pyright`; tests with `pytest` (via `uv run` if the project uses uv).
- **Hidden usages:** Django URLs, views referenced by string, admin registrations, signals, management commands, template tags, settings strings (`INSTALLED_APPS`, middleware); FastAPI `Depends`, routers, event handlers; pytest fixtures and `conftest.py`; Celery tasks; `__all__`; `getattr`/`importlib`; entry points in `pyproject.toml`.
- **Docs:** follow the existing docstring style (Google, NumPy, reST) and language.
- **Idioms:** comprehensions or `any`/`all` for simple selection; `match` for real case analysis; context managers for cleanup; keep `from __future__ import annotations` and existing typing style.

## TypeScript / JavaScript

- **Config:** `package.json` scripts, `tsconfig.json`, `eslint.config.*`/`.eslintrc*`, `.prettierrc*`, `biome.json`.
- **Checks:** the project's `lint`, `format`, `typecheck` and `test` scripts; otherwise `tsc --noEmit`, `eslint`, `prettier --check`/`biome check`, `vitest`/`jest`.
- **Hidden usages:** barrel files (`index.ts` re-exports), file-based routing (Next.js, Nuxt, SvelteKit), framework components registered by name (Vue global components, Angular modules and DI), decorators (NestJS, TypeORM), dynamic `import()`, exports used by other packages in a monorepo.
- **Docs:** keep TSDoc/JSDoc on exported APIs; drop JSDoc types that duplicate TypeScript types.
- **Idioms:** optional chaining and `??` instead of manual null checks; `map`/`filter`/`some`/`every` for simple transforms; avoid `any` added by the branch; discriminated unions over flag soups.

## Go

- **Config:** `go.mod`, `.golangci.yml`, `Makefile`.
- **Checks:** `gofmt`/`goimports`, `go vet`, `golangci-lint run`, `staticcheck`; `go test ./...` for affected packages.
- **Hidden usages:** exported identifiers used by other modules, interface satisfaction (implicit), `init()` side effects, reflection and struct tags, `//go:generate` and build tags, handlers registered on routers.
- **Docs:** doc comments on exported identifiers start with the identifier's name.
- **Idioms:** early returns on `err != nil`; wrap errors with context (`fmt.Errorf("…: %w", err)`) instead of swallowing them; small interfaces defined where they're consumed, not speculatively.

## Java / Kotlin

- **Config:** `pom.xml`, `build.gradle(.kts)`, Checkstyle/Spotless/ktlint/detekt config.
- **Checks:** the project's Maven/Gradle tasks (`./gradlew check`, `mvn verify`).
- **Hidden usages:** Spring annotations and component scanning, beans referenced by name, JPA entities, reflection, service loaders, XML config.
- **Idioms:** streams for simple pipelines; records/data classes for value types; avoid interfaces with a single implementation added only for "future" use.

## PHP / Laravel

- **Config:** `composer.json`, `phpstan.neon`, `pint.json`, `phpcs.xml`.
- **Checks:** `pint`/`php-cs-fixer`, `phpstan`/`larastan`, `php artisan test`/`pest`/`phpunit`.
- **Hidden usages:** routes, service providers, facades, container bindings, events and listeners, Blade components, config keys, magic methods.
- **Idioms:** `match` over nested ternaries; explicit return types; collection methods for simple transforms.

## Ruby / Rails

- **Config:** `Gemfile`, `.rubocop.yml`.
- **Checks:** `rubocop`, `bin/rails test` or `rspec`.
- **Hidden usages:** Rails conventions (controllers and views by name, callbacks, concerns), `send`/`public_send`, routes, initializers.

## Rust

- **Config:** `Cargo.toml`, `rustfmt.toml`, `clippy.toml`.
- **Checks:** `cargo fmt --check`, `cargo clippy`, `cargo test`.
- **Hidden usages:** `pub` items used by other crates, trait impls, macros, feature flags, `#[cfg]`.
- **Idioms:** `?` over manual matching on errors; iterator adapters for simple transforms; avoid `clone()`/`unwrap()` added just to satisfy the compiler.

## C# / .NET

- **Config:** `*.csproj`, `.editorconfig`, `Directory.Build.props`.
- **Checks:** `dotnet format --verify-no-changes`, `dotnet build`, `dotnet test`.
- **Hidden usages:** DI registrations, attributes, reflection, Razor views, configuration binding.

## SQL, shell and infrastructure files

- **SQL:** remove unused CTEs and columns added by the branch; keep migrations untouched once applied; follow the project's formatter (`sqlfluff`, if configured).
- **Shell:** `shellcheck`; keep `set -euo pipefail` style the project uses; quote variables.
- **Docker / Kubernetes / CI YAML:** remove unused stages, env vars and duplicated blocks the branch added; prefer anchors or templates the project already uses; validate with the project's linters (`hadolint`, `kubeconform`, `yamllint`) if configured.
