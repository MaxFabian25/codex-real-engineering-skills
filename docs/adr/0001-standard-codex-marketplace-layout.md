# Flat Codex plugin root

This repository uses a flat Codex plugin root: `.codex-plugin/plugin.json` and `skills/` live at the repository root. Marketplace catalogs are responsible for pointing at this root. The repo-local public marketplace manifest registers the plugin with a GitHub `url` source for this repository, and in local development the umbrella `local-codex` marketplace registers the plugin from `./plugins/codex-real-engineering-skills`.

The previous repo-local marketplace layout placed the plugin payload under `plugins/codex-real-engineering-skills/`. The hard cutover removes that nested payload and avoids compatibility shims so the repository shape matches the plugin source path used by marketplaces.
