# LLM-OVERVIEW — ai-voice-match
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A prompt-engineering-based service aimed at generating AI responses in a user's authentic voice without model retraining. Formally configured under specification `homelab.project/v1` as a service project (`ai-voice-match`) owned by `homelab`, currently in the `development` lifecycle phase with monitoring set to `standby`.

## Machine & Host Ownership
There is no multi-host information available; `homelab.yaml` specifies host `unknown` and managed_by `unknown` for unit `ai-voice-match`.

## What is actually built
The repository is in an early scaffolding stage and currently contains no application source code, API routes, or database schemas:
- **Homelab Service Contract (`homelab.yaml`)**: Defines project metadata under schema `homelab.project/v1` (`id: ai-voice-match`, `name: Ai Voice Match`, `kind: service`, `lifecycle: development`, `owner: homelab`, repository `https://github.com/Khamel83/ai-voice-match`). Specifies monitoring state `standby`, runtime unit `ai-voice-match` with unknown host/manager, health monitoring via `homelab-api` with zero active checks (`checks: []`), observability sink `homelab-api:/observations` with `sanitized` evidence policy, secret consumer `ai-voice-match` with empty references (`references: []`), empty repair operations (`repair_ids: []`), and empty dependencies (`required: []`, `optional: []`). Points operations documentation to `docs/OPERATIONS.md` (uncommitted) and index to `README.md`.
- **Application Modules & Subsystems**: No application code, prompt templates, inference logic, or service runtimes are present.
- **Data Models & Storage**: No database migrations, schemas, or persistence mechanisms are defined.
- **Repository Documentation & Metadata**: Base documentation files consisting of `README.md` (high-level value proposition), `CONTEXT.md`, `LICENSE`, and `LLM-OVERVIEW.md`.

## Canonical entry points
- `homelab.yaml`: Primary declarative contract defining project metadata, homelab integrations, runtime unit specification, and monitoring/observability configurations.
- `README.md`: High-level statement of purpose and documentation entry point.
- *(No executable binaries, scripts, or application runtime entry points currently exist in the codebase.)*
