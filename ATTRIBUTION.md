# Attribution

## Upstream source

- Project: `addyosmani/agent-skills`
- Original author: Addy Osmani
- Original skill: `skills/source-driven-development/SKILL.md`
- Exact source commit: `e997ac5b9a74eab332d5e9793bb38a38c8cfdd74`
- Commit-pinned source: https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74/skills/source-driven-development
- Upstream copyright: Copyright (c) 2025 Addy Osmani
- Upstream license: MIT, reproduced in full in `LICENSE`

## Kimi port

Kimi port by WestSen2. The plugin manifest and skill scaffold were generated through the Kimi plugin scaffold, then the upstream workflow was adapted into the bundled `SKILL.md`.

Changes from the pinned source:

- Retained only the portable `name` and `description` skill frontmatter.
- Adapted documentation discovery and retrieval to Kimi `WebSearch` and `FetchURL` capabilities.
- Replaced generic full-URL conversation citations with Kimi native `kimi-cite://web` citation rules while retaining official URLs in code comments where appropriate.
- Strengthened version detection to distinguish manifest ranges, lockfile resolutions, installed versions, and unknown versions.
- Required version applicability checks and explicit `UNVERIFIED API` labels for unresolved APIs or behavior.
- Made the prompt-injection safeguards self-contained instead of referring to another security skill.
- Preserved the official-source hierarchy, conflict handling, implementation discipline, and verification checklist.
- Added this attribution, standalone installation guidance, complete localization, and the full MIT license.

The resulting plugin is self-contained. It includes no hooks, setup scripts, symlinks, MCP servers, or references to unbundled skills.
