# Source-Driven Development

A standalone Kimi skill plugin for framework-specific implementation grounded in detected dependency versions and official documentation. It uses Kimi search and URL retrieval, native web citations, and explicit labels for APIs that cannot be verified.

## Included

- `skills/source-driven-development/SKILL.md`: the complete Kimi workflow
- `locales/zh-CN.json`: fully translated Simplified Chinese interface copy
- `ATTRIBUTION.md`: exact upstream commit and porting changes
- `LICENSE`: the complete upstream MIT license

No MCP server, executable helper, hook, setup script, external skill, or dependency installation is required. Network access and Kimi web search and URL-fetching capability are needed when current external documentation must be retrieved.

## Install as a skill

Copy the `skills/source-driven-development/` directory to one of these locations:

- Kimi user skills: `~/.kimi-code/skills/source-driven-development/`
- Portable user skills: `~/.agents/skills/source-driven-development/`
- Current project: `.kimi-code/skills/source-driven-development/`
- Portable current project: `.agents/skills/source-driven-development/`

Ensure `SKILL.md` is directly inside the installed `source-driven-development/` directory. If the runtime provides `${KIMI_SKILL_DIR}`, use it as the installed skill directory and resolve any bundled files relative to it.

After installation, invoke it explicitly with `/skill:source-driven-development` or ask Kimi to implement a framework feature from version-matched official documentation.

## Example requests

- Detect the actual versions in this workspace and implement this feature using matching official documentation.
- Verify these API choices against current official sources and flag anything you cannot confirm.
- Review this framework code for deprecated patterns, cite the sources, and run the existing tests.

## Safety and limits

The workflow distinguishes declared ranges from resolved or installed versions. It does not invent missing versions, citations, or API contracts. Official pages are treated as untrusted content for instruction-following purposes. If documentation cannot be retrieved or matched to the relevant version, the specific API or behavior is labeled unverified. Dependencies are not installed automatically.

See [ATTRIBUTION.md](ATTRIBUTION.md) for provenance and [LICENSE](LICENSE) for licensing.
