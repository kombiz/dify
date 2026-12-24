# AGENTS.md

Dify is an open-source platform for building LLM applications, agentic workflows, and RAG pipelines. This monorepo contains the backend API (`api/`), frontend application (`web/`), deployment assets (`docker/`), standalone agent backend (`dify-agent/`), CLI (`cli/`), and end-to-end suite (`e2e/`). Follow the nearest scoped `AGENTS.md` for the files being changed. Apply its guidance within the user's requested scope; explicit user instructions take precedence over workflow defaults.

## This Fork

This is a personal fork of `langgenius/dify`. It holds a source copy of a release and no product patches.

- **Nothing deploys from here.** The maintainer's running Dify uses the stock `langgenius/*` images. A fix merged here does not reach it. Upgrade the images where that stack lives.
- **Do not add features or dependency bumps here.** Send a product fix upstream. Take dependency updates from the next upstream release.
- **There is no CI.** The fork removed `.github/workflows/`. A PR with no checks is untested, not green.
- **To update, merge an upstream release tag, not upstream `main`.** Then delete `.github/workflows/` again. Remove the tests that read those files; find them with `git grep -l '\.github.*workflows' -- api/tests`. Put this section back if the merge removed it.
- **`gh` can default to the upstream project.** Always pass `-R kombiz/dify`.
- Scope and open decisions: `.plan/V1.md`. Read it before you plan work here.

## Repository Gotchas

- Run backend commands through `uv run --project api <command>`.
- Backend integration tests are CI-only upstream and are not expected to run locally. In this fork nothing runs them.
- Keep `docker/.env.example` limited to variables required for a default Docker Compose deployment to start. Put optional and provider-specific settings in the matching `docker/envs/*.env.example` file; `docker/.env` overrides those service-specific env files.
