# agenteca-claude-code

![Agenteca](.claude-plugin/icon.png)

The Agenteca plugin for **Claude Code**. It adds the `/hub` command and connects to the hosted Agenteca MCP server, so you can search, inspect, install, update and remove AI agent packages without leaving the tool.

Agenteca is a catalog and manager for agent packages: skills, agents, commands, hooks and MCP servers, installed from git repositories into Claude Code, Codex, GitHub Copilot and Cursor. Packages follow the OpenAPM format.

## Install

In Claude Code:

```
/plugin marketplace add agenteca/agenteca-claude-code
```

```
/plugin install agenteca@agenteca
```

To install packages, also install [`ahub`](https://github.com/Agenteca/agenteca-cli#install). Searching and reading work without it.

## Use

| Command                      | What it does                                               |
| ---------------------------- | ---------------------------------------------------------- |
| `/hub search <words>`        | Search the catalog                                         |
| `/hub info <package>`        | Show what a package contains before installing it          |
| `/hub install <package>`     | Install, after showing the plan and getting your agreement |
| `/hub update [package]`      | Update                                                     |
| `/hub remove <package>`      | Remove the package and its files                           |
| `/hub list`, `/hub outdated` | Installed packages, available updates                      |

The skill is named `hub` inside the `agenteca` plugin, so its full name is `/agenteca:hub`. The short form `/hub` works as long as no other command uses that name.

## What this plugin connects to, runs and writes

Nothing here is hidden; this section lists all of it.

- **It connects to one remote MCP server, which only reads.** Searching and reading packages goes through the Agenteca MCP server at `https://agenteca.org/mcp` (`catalog_search`, `package_info`, `catalog_uses`). Nothing is started on your computer for that.
- **It runs `ahub` only to install, update or remove, and only with your approval.** `ahub` is the open-source Agenteca command line ([`@agenteca/cli`](https://github.com/Agenteca/agenteca-cli), Apache-2.0), which you install yourself once: see [its installation](https://github.com/Agenteca/agenteca-cli#install). The plugin never installs it. Claude Code asks you before each command; the skill first shows the plan (`--dry-run`) and applies it only after you agree. Without `ahub`, searching and reading still work.
- **It fetches the git repositories of the packages you install.** `ahub` clones them with `git`. No code from a package is executed during installation.
- **It writes files in your project, after you agree.** Installing a package writes that package's agents, skills, commands, hooks and MCP server entries into your project, plus `apm.yml` and `apm.lock.yaml`. Every write is listed in a plan first, and a file you edited by hand is never overwritten without a separate agreement.
- **What it sends, and to whom.** The hosted MCP server receives your searches and the names of the packages you read. `ahub` contacts npm, the git hosts of the packages you install and the Agenteca catalog; after you install or update a package listed there, it tells the catalog the package name, its version and the target tool, to count installs: no identifier, no IP address kept, nothing about your project. The first time, it explains this and sends nothing. To turn it off: `ahub config set install-count off` (or `DO_NOT_TRACK=1`). Details: [agenteca.org/privacy](https://agenteca.org/privacy).
- **It reads no credentials.** Access to private repositories relies on your existing git configuration.
- **It has no hooks.** The plugin itself contains one skill and the declaration of the hosted MCP server.

To search, read and install through MCP tools from your own computer instead, use the local server [`@agenteca/mcp`](https://github.com/Agenteca/agenteca-mcp).

The [privacy policy](PRIVACY.md) gives the same information in detail.

Each package is scanned before installation (invisible Unicode, download-and-execute commands, and similar patterns). A package with a critical finding cannot be installed from the agent. The scan catches known tricks; it does not prove a package is safe, so read what you install.

## What is in this repository

| File                              | Role                                                                 |
| --------------------------------- | -------------------------------------------------------------------- |
| `.claude-plugin/plugin.json`      | Plugin manifest                                                      |
| `.claude-plugin/marketplace.json` | One-plugin marketplace, for direct installation from this repository |
| `skills/hub/SKILL.md`             | The `/hub` skill                                                     |
| `.mcp.json`                       | Declaration of the hosted MCP server (`https://agenteca.org/mcp`)    |

## Status

Version 0.3.2. Searching and reading go through `https://agenteca.org/mcp`; installing runs your `ahub`. Checked: the validation of `.github/workflows/ci.yml` passes. Not checked: a real installation through `/plugin marketplace add`, and running `/hub` in a session.

The skill and the MCP server's tools are written in English; Claude answers in your language. Messages coming from `ahub` follow `AHUB_LANG` (`en`, `fr`, `es`, `zh`, `hi`), or your system's language.

## Development

The validation runs in `.github/workflows/ci.yml`: the Claude plugin directory accepts only Markdown, text, JSON, YAML and images in the submitted folder, so no script is kept in this repository.

## License

Apache-2.0.
