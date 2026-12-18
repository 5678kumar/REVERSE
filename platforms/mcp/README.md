# Generic MCP integration

REA's MCP server is part of the upstream REA project. This companion does not reimplement it.

1. Install a specific upstream REA release using its official documentation.
2. Read the release's MCP setup section and inspect the exact launcher command and arguments.
3. Add that command to your MCP client's configuration using the schema required by that client.
4. Restart/reload the client and verify the REA tools are listed.
5. Keep the REA CLI and MCP server version aligned.

The upstream repository currently contains plugin-specific launcher configuration and documents `npx rea-agents setup`. Those details may evolve. Use the files and documentation from the exact version you install rather than copying stale configuration from this companion.

Do not expose an MCP server to an untrusted network. Prefer local stdio transport unless the upstream documentation and your security review justify another transport.
