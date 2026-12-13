# Privacy policy — Agenteca plugin for Claude Code

Effective date: 13 December 2026.

This policy covers the Agenteca plugin for Claude Code (this repository), the hosted Agenteca MCP server it connects to (`https://agenteca.org/mcp`) and the `ahub` command line it runs with your approval (`@agenteca/cli`, `@agenteca/core`). Questions: <agenteca@proton.me>.

## In short

The plugin has no account. To search and read packages, it connects to the hosted Agenteca MCP server, <https://agenteca.org/mcp>, which only reads the catalog. When you install or update a package listed in an Agenteca catalog, `ahub` tells that catalog the package name, its version and the target tool, so that installs can be counted: no identifier, no IP address kept, nothing about your project. You can turn this off.

## What runs, and where

- **Searching and reading** run on the hosted Agenteca MCP server. Nothing is started on your computer for that.
- **Installing, updating and removing** run `ahub` on your computer, only when Claude Code asks you and you accept: `npx -y @agenteca/cli@0.2.4 …`.
- **Files it writes.** When you agree to an installation, update or removal, `ahub` writes or removes the package's files in your project (or in your home folder for a user-scope installation), plus `apm.yml` and `apm.lock.yaml`, and keeps a cache of the git repositories it read (`~/.cache/ahub`). It writes its settings to `~/.config/ahub/config.json`. These files stay on your computer.

## Network requests

| Destination | When | What it receives |
|---|---|---|
| The Agenteca MCP server (`agenteca.org/mcp`) | When you search the catalog or read a package | Your search words, the names of the packages you read, your IP address |
| The Agenteca catalog that lists a package you install or update (`agenteca.org` by default) | After an installation or update, unless install counts are off | The package name, its version, the target tool, your IP address (used for one day in memory to count one computer once, never written down) |
| The npm registry (`registry.npmjs.org`) | When `npx` downloads `@agenteca/cli` and its dependencies, for an installation you accepted | The names and versions of these packages, your IP address |
| The git hosts of the packages you name (for example GitHub) | When you install or update a package | The repository requested, your IP address, and the credentials of your own git configuration for private repositories |
| The catalogs (registries) you add yourself | When you search a catalog | Your search terms, your IP address |

npm, the git hosts and the catalogs you add handle that information under their own privacy policies. The Agenteca catalog handles it as described on <https://agenteca.org/privacy>.

## Install counts

The first time `ahub` would send a count, it explains it and sends nothing: counting starts with the next installation. Counts are off when `DO_NOT_TRACK` is set and in continuous integration. To turn them off for good: `ahub config set install-count off`. The Agenteca catalog only keeps a total per package, day and tool.

## Credentials

The plugin asks for no password, token or key. Access to private repositories relies on your existing git configuration; `ahub` does not read, store or send your credentials itself.

## Claude

What the plugin's tools return (catalog results, package contents, installation plans) becomes part of your conversation with Claude, and is handled under Anthropic's terms and privacy policy.

## Retention

The Agenteca catalog keeps install counts as totals per package, day and tool, with nothing that identifies you, and a server log of limited size (see <https://agenteca.org/privacy>). The local files above remain until you delete them.

## Children

The plugin is a developer tool and is not intended for people under 18.

## Changes

Changes to this policy are published in this repository, and its history shows every version.
