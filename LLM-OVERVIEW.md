<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=d512207d5a01c7c47d144a51cbfbbc4d0c3e88bd45c3d44d30c5c9241b68c963 managed=a6cf889621feac9c4057c0f77eb2e3330a755183566a3bd44fa64880120d647d -->
# LLM-OVERVIEW — ai-voice-match
> Current compressed briefing. Updated 2026-09-24. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A service project (`ai-voice-match`) owned by `homelab` in the `development` lifecycle stage. The stated objective is generating AI responses matching authentic user voice characteristics through prompt engineering without requiring model training. The repository is currently an early-stage scaffold with configuration contracts and documentation, without functional application code.

## Machine & Host Ownership
There is no multi-host information available; `homelab.yaml` lists production host and manager as `unknown` (`unit: ai-voice-match`), and the live status probe is disabled.

## What is actually built
- **Service Contract (`homelab.yaml`)**:
  - Validates against `homelab.project/v1`.
  - Service metadata: `id: ai-voice-match`, `name: Ai Voice Match`, `kind: service`, `lifecycle: development`, `owner: homelab`.
  - Runtime configuration: Production unit named `ai-voice-match`, with `host: unknown` and `managed_by: unknown`.
  - Health & Monitoring: Monitoring state is in `standby`; health reporting configured via `homelab-api` with no defined checks (`checks: []`).
  - Observability: Event sink set to `homelab-api:/observations` under a `sanitized` evidence policy.
  - Secrets & Dependencies: Zero required or optional external package dependencies; broker consumer set to `ai-voice-match` with empty secret references (`references: []`).
  - Operations & Docs: Empty repair registry (`repair_ids: []`); registers `README.md` as documentation index and references `docs/OPERATIONS.md`.
- **Documentation & Baseline Files**:
  - `README.md`: One-line project summary defining the voice prompt engineering scope.
  - `CONTEXT.md`, `LICENSE`, `LLM-OVERVIEW.md`: Baseline repository metadata and tracking files.
- **Source Code & Services**:
  - No application runtime code, API routing, database schemas, or prompt templates are implemented yet.

## Canonical entry points
- `homelab.yaml`: Core project lifecycle, monitoring, runtime unit, and infrastructure specification.
- `README.md`: Project description and documentation root.
<!-- janitor:end:overview -->
