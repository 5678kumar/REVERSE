# REA Cross-Platform Toolkit

A companion distribution that packages a portable AI skill and platform-specific integration templates for [REA — Reverse Engineer Anything](https://github.com/morluto/rea).

> This repository is an independent companion project. It does not include, fork, or replace REA's analysis engine.

## What it provides

- A portable `SKILL.md` for software investigation and evidence-based reverse engineering.
- Integration templates for OpenAI Codex, Claude Code, Cursor, and generic MCP clients.
- A safety-first workflow for authorized analysis, documentation, and feature reconstruction.
- Installation and verification instructions.

## Requirements

- Node.js version supported by the upstream REA release. Check the upstream `package.json` before installation.
- The upstream REA package and any analysis tools required for your target.
- Access only to software, devices, accounts, and data you own or are explicitly authorized to inspect.

## Quick start

1. Read [LEGAL-AND-SAFETY.md](LEGAL-AND-SAFETY.md).
2. Install/configure upstream REA using its official instructions: <https://github.com/morluto/rea>.
3. Install the skill for your agent using [INSTALL.md](INSTALL.md).
4. Configure the MCP server using the current upstream instructions. Do not assume that copying the skill alone installs REA's MCP server or native analysis engines.
5. Run the smoke tests in [tests/SMOKE-TESTS.md](tests/SMOKE-TESTS.md).

## Project layout

```text
skills/rea-reverse-engineering/SKILL.md   Portable skill
platforms/codex/                          Codex setup guide and config template
platforms/claude/                         Claude plugin manifest template
platforms/cursor/                         Cursor setup guide and config template
platforms/chatgpt/                        ChatGPT custom-instructions template
platforms/mcp/                             Generic MCP notes
docs/                                      Workflow and safety references
tests/                                     Manual acceptance tests
```

## Important compatibility note

Agent plugin and MCP configuration schemas can change. The files under `platforms/` are integration templates, not a claim that every platform can install the same plugin archive. Follow the platform's current documentation and the upstream REA setup instructions.

## License

The original REA project is MIT-licensed by its author. This companion's original documentation and templates are provided under the MIT License in this repository. REA trademarks, third-party dependencies, analysis tools, and target software retain their own terms. See [NOTICE.md](NOTICE.md).
