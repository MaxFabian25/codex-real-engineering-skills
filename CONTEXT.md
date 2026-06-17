# Codex Real Engineering Skills

This context defines the release and packaging language for the Codex Real Engineering Skills repository.

## Language

**Codex Marketplace**:
A catalog that Codex can register with `codex plugin marketplace add`.
_Avoid_: Skill folder, plugin cache, plugin root

**Plugin Bundle**:
The installable Codex plugin at the repository root.
_Avoid_: Marketplace root, skill root

**Skill Pack**:
The set of workflow skills exposed by the plugin bundle.
_Avoid_: App, MCP server

**Upstream Source**:
Matt Pocock's original MIT-licensed `skills` repository.
_Avoid_: Vendor copy, private source

**Public Release**:
The repository state that is safe to make visible on GitHub.
_Avoid_: Local install, cache refresh

## Relationships

- A **Codex Marketplace** contains an entry that points at this repository's **Plugin Bundle**.
- The **Plugin Bundle** exposes one **Skill Pack**.
- The **Skill Pack** is adapted from the **Upstream Source**.
- A **Public Release** requires clear attribution, install instructions, privacy notes, and security reporting guidance.

## Example dialogue

> **Dev:** "Can I install the **Skill Pack** directly from this repo?"
> **Domain expert:** "Enable the **Plugin Bundle** through a **Codex Marketplace** entry. Codex will hydrate the flat root and expose the namespaced skills."

## Flagged ambiguities

- "Repo install" previously meant both direct skill-root copying and marketplace registration. Resolved: public installation means enabling the **Plugin Bundle** through a marketplace entry.
