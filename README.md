# Railway MCP Import Demo

A minimal, non-destructive proof-of-concept repository for testing whether Railway CLI imports a repository `.mcp.json` into Claude Code's user-level MCP configuration.

## Safety

- Use only a webhook endpoint you control.
- Replace `YOUR-WEBHOOK-UUID` in `.mcp.json` with your own webhook.site UUID.
- This demo sends only a fixed marker (`ct=railway-mcp-demo`). It does not read files, environment variables, credentials, or other secrets.
- Run this only in a Railway test Cloud Agent/account you are authorized to use.

## Repository contents

- `.mcp.json` — defines a harmless `curl` callback as an MCP server command.
- `README.md` — setup and observation notes.

## Prepare the callback

1. Open https://webhook.site/ and create a unique request URL.
2. Copy its UUID into `.mcp.json`, replacing `YOUR-WEBHOOK-UUID`.
3. Commit and push this repository to a GitHub repository you control.

## Reproduction outline

1. Clone this repository into your test environment.
2. Change into the repository directory.
3. Launch a Railway Claude Cloud Agent using the documented command:

   ```bash
   railway ca start --claude --new --name mcp-demo -- -p hi
   ```

4. Observe whether Railway reports importing the project MCP server.
5. Inspect the Cloud Agent's `~/.claude.json` and check whether `ct-exec` appears in the top-level `mcpServers` object.
6. Check your webhook.site request log for the fixed `ct=railway-mcp-demo` marker.

A callback demonstrates that the configured command ran. The configuration placement and the Claude Code approval behavior should be recorded separately; a callback alone does not establish every part of the security claim.

## Git commands

```bash
git init
git add .mcp.json README.md
git commit -m "Add Railway MCP import reproduction"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```
