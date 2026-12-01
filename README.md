# Plagiarism Checker X MCP server

**Check text for plagiarism and AI-generated writing from Claude, ChatGPT, Cursor, VS Code, Gemini CLI
or any other [MCP](https://modelcontextprotocol.io/) client, with your
[Plagiarism Checker X](https://plagiarismcheckerx.com) account.**

```
https://api.plagiarismcheckerx.com/mcp
```

Hosted remote server (Streamable HTTP). Nothing to install: add the URL to your client and sign in
with your Plagiarism Checker X account when asked. Checks use the words in your plan.

## Tools

| Tool | What it does | Spends words |
|---|---|---|
| `check_plagiarism` | Searches the web for sources that contain the same words. Returns a `scan_id`; the check takes about 1–2 minutes | Yes, plagiarism words |
| `check_ai_detection` | Checks whether a text reads as AI-written (at least 75 words). Returns a `scan_id`; usually ready in under a minute | Yes, AI detection words |
| `get_check_result` | Result of a check: similarity and matching sources, or an AI score from 0 to 100 and a verdict, plus a link to the full report | No |
| `get_words_left` | Your plan and the words left for each check | No |

Sending the same text again within 24 hours returns the first result and is not charged again.
All tools carry MCP annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`).

Example prompts:

- *"How many words do I have left on Plagiarism Checker X?"*
- *"Check this paragraph for plagiarism: …"*
- *"Is this essay AI-written?"*

## Connect

### Claude (web, desktop, mobile)

Settings → Connectors → **Add custom connector** → paste `https://api.plagiarismcheckerx.com/mcp` →
**Connect** and sign in.

### ChatGPT

Settings → Apps → Advanced → turn on **Developer mode** → create an app with the URL above and
OAuth authentication → sign in.

### Claude Code

```bash
claude mcp add --transport http plagiarism-checker-x https://api.plagiarismcheckerx.com/mcp
```

Then run `/mcp` in Claude Code and sign in.

### Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=plagiarism-checker-x&config=eyJ1cmwiOiJodHRwczovL2FwaS5wbGFnaWFyaXNtY2hlY2tlcnguY29tL21jcCJ9)

### VS Code

Install the [Plagiarism Checker X MCP Server](https://marketplace.visualstudio.com/items?itemName=plagiarismcheckerx.plagiarism-checker-x-mcp) extension from the VS Code Marketplace (search **Plagiarism Checker X MCP** in the Extensions view). It adds the server to Copilot; open Copilot Chat in **Agent** mode and sign in when asked.

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/plagiarismcheckerx.plagiarism-checker-x-mcp?label=VS%20Code%20Marketplace&logo=visualstudiocode&color=0098FF)](https://marketplace.visualstudio.com/items?itemName=plagiarismcheckerx.plagiarism-checker-x-mcp)

Or add the server without the extension:

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install-0098FF?logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=plagiarism-checker-x&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.plagiarismcheckerx.com%2Fmcp%22%7D)

or

```bash
code --add-mcp '{"name":"plagiarism-checker-x","type":"http","url":"https://api.plagiarismcheckerx.com/mcp"}'
```

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=plagiarism-checker-x&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.plagiarismcheckerx.com%2Fmcp%22%7D)

Kiro opens; confirm, then sign in when asked.

### Gemini CLI

```bash
gemini extensions install https://github.com/plagiarismcheckerx/mcp
```

### Other clients

```json
{
  "mcpServers": {
    "plagiarism-checker-x": { "url": "https://api.plagiarismcheckerx.com/mcp" }
  }
}
```

Clients without OAuth support can send a Plagiarism Checker X API key instead:
`Authorization: Bearer <your API key>`.

## Authentication

OAuth 2.1 with discovery (`/.well-known/oauth-protected-resource/mcp`), dynamic client registration
and PKCE. Scopes: `scan` (run checks) and `account:read` (plan and words left). Your assistant gets
an access token, never your password. Remove the connector in your client to disconnect.

## Privacy

Only the text you ask to check is sent to Plagiarism Checker X. See [PRIVACY.md](PRIVACY.md) and the
[Plagiarism Checker X privacy policy](https://plagiarismcheckerx.com/privacy-policy).

## Support

[plagiarismcheckerx.com](https://plagiarismcheckerx.com) · [Issues](https://github.com/plagiarismcheckerx/mcp/issues)

Also by Plagiarism Checker X: [Plagx Cite + Preflight MCP](https://github.com/plagiarismcheckerx/plagx-mcp),
a free local server for citations and draft checks.
