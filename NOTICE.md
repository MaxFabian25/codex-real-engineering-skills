# Notice

This repository packages Codex-native adaptations of Matt Pocock's engineering workflow skills.

## Upstream Source

- Upstream repository: <https://github.com/mattpocock/skills>
- Upstream commit referenced by this plugin: `bddb833cbaa322ff89d07e490530860aa73a4293`
- Upstream license: MIT

## Adaptation Notes

The adapted version keeps the skill intent and workflow language while packaging the content as a flat Codex plugin:

- Adds `.codex-plugin/plugin.json` metadata.
- Moves the skill payload under the repository-root `skills/` directory.
- Uses Codex namespaced skill triggers such as `codex-real-engineering-skills:tdd`.

The original MIT license notice is preserved in [LICENSE](LICENSE).
