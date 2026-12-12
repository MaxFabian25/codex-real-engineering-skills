# Public Codex plugin and marketplace

Keep this repository self-contained, with `.codex-plugin/plugin.json` and `skills/` at the [flat root](docs/adr/0001-standard-codex-marketplace-layout.md).

- Point catalogs at that root. The public marketplace uses this repository's GitHub `url`. For local development, the `local-codex` marketplace uses `./plugins/codex-real-engineering-skills`.
- Never restore the nested `plugins/codex-real-engineering-skills/` payload or entries pointing to it, even for compatibility.
- Never make direct installs into `~/.codex/skills` or `~/.agents/skills` the primary route.
- Prefer hard cutovers. Remove stale install routes and metadata instead of keeping shims.

## Release authority

Before adding automation, consult `CONTEXT.md` for terms, `docs/adr/` for packaging decisions, and `docs/release-checklist.md` for release checks. Follow `NOTICE.md`, `PRIVACY.md`, and `SECURITY.md` for legal, privacy, and reporting boundaries.

Use scripts only for deterministic steps. These documents set policy. Generated indexes, validators, and hidden scripts cannot override them.

When packaging changes, use [the release checklist](docs/release-checklist.md) to verify that `.codex-plugin/plugin.json` parses as JSON and the expected `skills/` entrypoints exist. Test a Git-backed marketplace install from GitHub. In a real Codex home with the plugin enabled, verify the namespaced skills in `codex debug prompt-input`.
