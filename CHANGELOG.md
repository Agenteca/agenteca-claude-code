# Changelog

## [Unreleased]

## [0.3.3] - 2026-12-19

### Changed

- The CI check that forbids invisible characters gives them as code point ranges, and now covers every text file: no file of the repository contains them, not even written as escapes.
- New Agenteca icon, the "network of agents" (an A made of linked nodes).

## [0.3.2] - 2026-12-13

### Changed

- The CI check that forbids package runners spells their names with a character class and now covers `.github/` too: no file of the repository contains them any more.

## [0.3.1] - 2026-12-13

### Changed

- Installing, updating and removing run the `ahub` command that the user installed, never a package fetched on the fly: the Claude plugin directory refuses plugins that run packages from npm. Without `ahub`, the skill points to its installation and stops; searching and reading still work.

## [0.3.0] - 2026-12-13

### Changed

- Searching and reading packages go through the hosted Agenteca MCP server, `https://agenteca.org/mcp` (read only: `catalog_search`, `package_info`, `catalog_uses`): nothing is started on the computer for that. Installing, updating and removing run `@agenteca/cli` 0.2.4 from npm, which Claude Code asks the user to approve, after the skill has shown the plan.
- The README and the privacy policy says what is sent to whom: the searches to the hosted server, and the anonymous install counts of `ahub` (they used to say that nothing was sent).
- The plugin check runs in the CI workflow: the Claude plugin directory accepts only Markdown, text, JSON, YAML and images in the submitted folder.

## [0.2.0] - 2026-12-13

### Added

- `/hub` with no argument opens the catalog (`catalog_browse`), shown as an interactive view in hosts that support MCP Apps.

### Changed

- The `hub` skill lists OpenCode (`opencode`) among the tools to install for.
- `/hub` knows that the official catalog works with no setup, and shows results as short cards with the web page of each package. Starts `@agenteca/mcp` 0.2.0.

## [0.1.0] - 2026-11-14

### Added

- `hub` skill (`/hub search|info|install|update|remove|list|outdated`).
- Declaration of the `agenteca` MCP server, pinned to an exact version.
- Marketplace file in the tool's native format.
