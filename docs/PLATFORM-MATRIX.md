# Platform matrix

| Platform | Shared skill | Integration approach | Notes |
|---|---|---|---|
| OpenAI Codex | `SKILL.md` | Copy skill; configure upstream MCP separately | Do not assume skill installs MCP |
| Claude Code | `SKILL.md` | Skill plus validated plugin marketplace packaging | Validate manifest against current schema |
| Cursor | `SKILL.md` | Copy skill; configure upstream MCP separately | Use current Cursor MCP docs |
| ChatGPT | Reusable instructions | Custom GPT instructions or prompt | Not a native plugin install |
| Generic MCP agent | Optional skill | Configure upstream MCP server | Client-specific config schema |
