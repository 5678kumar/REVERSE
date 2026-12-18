# Installation

## 1. Install upstream REA

Start with the official repository and follow its current installation guide:

<https://github.com/morluto/rea>

The upstream README currently describes `npx rea-agents setup` as its agent setup entry point. Verify the command and supported Node.js version against the release you install.

Important: installing this skill does not itself install the REA MCP server, REA CLI, native analysis providers, or external tools such as Ghidra, IDA, or Hopper.

## 2. Install the skill

Copy `skills/rea-reverse-engineering/` into the skill directory supported by your agent.

### OpenAI Codex

Copy to:

```text
.agents/skills/rea-reverse-engineering/
```

Codex should discover the `SKILL.md` in that directory. See `platforms/codex/README.md`.

### Claude Code

Use the skill directory documented by your Claude Code version, or install the companion through a Claude plugin marketplace after packaging it as a marketplace repository. See `platforms/claude/README.md`.

### Cursor

Copy the skill into the project-level agent skills directory supported by your Cursor version. See `platforms/cursor/README.md`.

### ChatGPT

ChatGPT does not automatically install arbitrary third-party agent plugin folders. Copy the contents of `platforms/chatgpt/INSTRUCTIONS.md` into a custom GPT's instructions or use them as a reusable prompt. MCP connectivity depends on the ChatGPT plan, workspace policy, and supported connector configuration.

## 3. Configure MCP

Use the MCP configuration instructions shipped with the exact upstream REA release you installed. Do not blindly copy a command from this template: launcher names, arguments, and configuration schema may change.

See `platforms/mcp/README.md`.

## 4. Verify

Run the checks in `tests/SMOKE-TESTS.md`. A skill can be discovered even when the MCP server is not connected; verify both independently.
