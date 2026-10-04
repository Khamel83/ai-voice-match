# LLM-OVERVIEW — ai-voice-match
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`ai-voice-match` is a homelab-owned service intended to generate AI responses mimicking an authentic individual voice using prompt engineering without custom model training. The project is currently in the `development` lifecycle stage with monitoring in `standby`.

## Machine & Host Ownership
No multi-host information is available; production runtime host and managing entity are recorded as `unknown` (target unit: `ai-voice-match`) in `homelab.yaml`, and live status probes are disabled.

## What is actually built
The repository currently contains governance configuration, contract metadata, and documentation scaffolding. No executable application code, data models, prompt templates, or API routes have been implemented.

- **Service Contract (`homelab.yaml`)**:
  - **Schema & Identity**: `homelab.project/v1` specification declaring project ID `ai-voice-match`, name `Ai Voice Match`, repository URL `https://github.com/Khamel83/ai-voice-match`, kind `service`, lifecycle `development`, and owner `homelab`.
  - **Runtime Definition**: Target production systemd/service unit `ai-voice-match`, with runtime host and manager marked `unknown`.
  - **Health & Monitoring**: Monitoring state is `standby`. Health telemetry source points to `homelab-api` with no configured health checks (`checks: []`).
  - **Observability**: Event sink configured to `homelab-api:/observations` under a `sanitized` evidence policy.
  - **Dependencies & Secrets**: Zero package or external dependencies (`required: []`, `optional: []`). Secrets broker consumer configured as `ai-voice-match` with no references (`references: []`).
  - **Operations**: Zero active repair procedures (`repair_ids: []`). Documentation mapping references `README.md` as the index and `docs/OPERATIONS.md` (unimplemented) as the operations guide.
- **Repository Files**:
  - `README.md`: Basic description of prompt-engineered authentic voice generation.
  - `CONTEXT.md`: Context tracker for repository state.
  - `LICENSE`: Legal licensing file.
  - `LLM-OVERVIEW.md`: Architectural briefing file.

## Canonical entry points
- **Contract Specification**: `homelab.yaml` serves as the declarative configuration entry point for Homelab service orchestration.
- **Documentation**: `README.md` defines the project concept.
- **Runtime Execution**: None. No CLI, daemon, server entry point, or container runtime files exist in the codebase.
