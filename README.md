<p align="center">
  <img src="assets/logo-400.png" width="96" height="96" alt="Employee Store">
</p>

<h1 align="center">Employee Store MCP server</h1>

<p align="center">
  Japanese AI tool comparison data for your AI agent: pricing, free plans, Japanese support and the date each fact was checked.<br>
  Read-only · no sign-in · free · Streamable HTTP
</p>

<p align="center">
  <a href="https://employeestore.app/mcp">Setup guide (Japanese)</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=app.employeestore">MCP Registry</a> ·
  <a href="#日本語">日本語</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/app.employeestore/employee-store"><img src="https://glama.ai/mcp/connectors/app.employeestore/employee-store/badges/score.svg" alt="Employee Store MCP connector on Glama"></a>
</p>

```
https://employeestore.app/api/mcp
```

[Employee Store](https://employeestore.app) is a Japanese media site, run by NexAI Inc., that compares AI tools for work using only what each tool's official site and pricing page say, and records the date it checked them. This MCP server lets Claude, ChatGPT, Codex, Cursor, VS Code, Gemini CLI, Cline and other MCP clients search and compare that data inside a conversation.

This repository holds **configuration and documentation only** (client configs, a Gemini CLI extension, a Cursor plugin manifest, the MCP Registry `server.json` and logos). The server itself is hosted by Employee Store; there is nothing to build or run.

## Tools

| Tool | What it does |
| --- | --- |
| `search_tools` | Search AI tools by keyword, genre, free plan and Japanese support. Sort by relevance, newest or name. Up to 20 results. |
| `get_tool` | One tool's summary, who it suits, lowest paid plan and notes, free plan, Japanese support, strengths, cautions, sources and checked date. |
| `compare_tools` | Compare 2 to 5 tools side by side: free plan, lowest paid plan, Japanese support, who it suits, strengths and cautions. |
| `list_genres` | The 7 genres with the number of tools in each and their comparison page URLs. |
| `list_new_tools` | Tools added in the last N days (up to 90), newest first, up to 50. |
| `search_skills` | Search Skills for AI agents (Claude Code, Codex and others) published on GitHub. |
| `get_skill` | One Skill's description, use cases, install steps from its README, supported agents, license and checked date. |
| `search_articles` | Search Japanese articles on choosing and using AI tools and AI agents. Returns title, summary and URL. |

Every tool is annotated `readOnlyHint: true`, `destructiveHint: false`, `openWorldHint: false`. Results carry `url` (the Employee Store page) and `checkedAt` (YYYY-MM-DD).

## Add it to your client

Every client uses the same URL. No API key or account is needed.

### Claude Code

```bash
claude mcp add --transport http employee-store https://employeestore.app/api/mcp
```

Add `--scope user` to use it in every project. Docs: [Claude Code MCP](https://code.claude.com/docs/en/mcp)

### Codex (CLI and IDE extension)

```bash
codex mcp add employee-store --url https://employeestore.app/api/mcp
```

or in `~/.codex/config.toml`:

```toml
[mcp_servers.employee-store]
url = "https://employeestore.app/api/mcp"
```

Docs: [Codex MCP](https://developers.openai.com/codex/mcp)

### Claude (Desktop and web)

1. Open the connectors page (claude.ai/customize/connectors).
2. Choose **+ Add**, then **Add custom connector**.
3. Paste `https://employeestore.app/api/mcp`, choose **Continue**, and pick **No sign-in**.
4. Choose **Add**. Turn it on from **+ → Connectors** in a chat.

The free plan allows one custom connector. Docs: [Claude Help Center](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### Cursor

Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "employee-store": {
      "url": "https://employeestore.app/api/mcp"
    }
  }
}
```

Docs: [Cursor MCP](https://cursor.com/docs/mcp). This repository is also laid out as a Cursor plugin (`.cursor-plugin/plugin.json` + `mcp.json`).

### VS Code

```bash
code --add-mcp '{"name":"employee-store","type":"http","url":"https://employeestore.app/api/mcp"}'
```

or add a workspace-root `.mcp.json`:

```json
{
  "mcpServers": {
    "employee-store": {
      "type": "http",
      "url": "https://employeestore.app/api/mcp"
    }
  }
}
```

Docs: [VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)

### Gemini CLI

Install this repository as an extension (adds the server and a short usage note):

```bash
gemini extensions install https://github.com/nexai-inc/employee-store-mcp
```

or add only the server:

```bash
gemini mcp add --transport http --scope user employee-store https://employeestore.app/api/mcp
```

Docs: [Gemini CLI extensions](https://geminicli.com/docs/extensions/) · [MCP servers](https://geminicli.com/docs/tools/mcp-server/)

### Cline

In the Cline panel: **MCP Servers → Remote Servers**, enter the name `employee-store`, the URL `https://employeestore.app/api/mcp`, choose **Streamable HTTP**, then **Add Server**. Or add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "employee-store": {
      "type": "streamableHttp",
      "url": "https://employeestore.app/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `"type": "streamableHttp"` explicitly; without it Cline uses the legacy SSE transport. Docs: [Cline remote servers](https://docs.cline.bot/mcp/connecting-to-a-remote-server). Agents can follow [llms-install.md](llms-install.md).

### Other clients

Add `https://employeestore.app/api/mcp` as a Streamable HTTP server with no authentication. The server is stateless: it answers the 2026-07-28 protocol and earlier versions that start with `initialize`.

## Example prompts

The data is in Japanese. Product names work in any language; for topics, Japanese keywords match best (for example 議事録 = meeting notes, 請求書 = invoices, 採用 = recruiting).

- 「無料で使える議事録のAIツールを3つ。日本語対応のものだけ」
- "What does Rimo cost, and what should I watch out for?"
- "Compare Rimo, LINE WORKS AiNote and Aitane in a table."
- "Which AI tools were added to Employee Store in the last 7 days?"
- "List free customer-support AI tools that work in Japanese."
- "Find a Skill for working with PDF files and tell me how to install it."

## Limits

| | |
| --- | --- |
| Access | Read-only. No writes, no messages sent, no sign-in. |
| Rate | 60 requests per minute per IP address. Above that it returns HTTP 429 with `Retry-After`. |
| Results | Up to 20 per search, 50 new tools, 2 to 5 tools per comparison. Queries up to 100 characters. |
| Prices | As of each `checkedAt` date. Prices and plans change; confirm on the official pricing page before buying. |

## Privacy and support

- Privacy policy: <https://employeestore.app/en/privacy> (section 5 covers what the MCP server receives: tool name and inputs, IP address and User-Agent; inputs and IP addresses are not stored in a database).
- Terms: <https://employeestore.app/en/terms>
- Support: [contact@nexai.jp](mailto:contact@nexai.jp) or the [contact form](https://employeestore.app/en/contact). When reporting a problem, include the client and version, the time, the tool and input, and the error text or HTTP status. Do not send passwords, API keys or personal information.
- Listing corrections: [contact form](https://employeestore.app/contact)

## Repository contents

| Path | Purpose |
| --- | --- |
| `server.json` | Entry in the official MCP Registry (`app.employeestore/employee-store`) |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension (remote server via `httpUrl`) and its context note |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor plugin manifest and its MCP server config |
| `llms-install.md` | Setup steps for AI agents (Cline and others) |
| `assets/` | Logos: 400×400 and 512×512 PNG, light and dark, plus SVG |

## License

MIT for the configuration files and documentation in this repository. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The Employee Store name and logo, and the data returned by the server, are not covered by this license.

---

## 日本語

Employee Store（運営：NexAI株式会社）の公開MCPサーバーの設定と説明を置いたリポジトリです。Claude Code・Codex・Claude・Cursor・VS Code・Gemini CLI などに1行足すと、AIツール（670件・2026-12-20時点）の料金・無料プラン・日本語対応・確認日や、AIエージェントのSkills、記事をAIが会話の中で探して比べられます。

- URL：`https://employeestore.app/api/mcp`（Streamable HTTP・認証なし・読み取り専用・無料）
- つなぎ方の詳しい案内：<https://employeestore.app/mcp>
- 道具は8つ：`search_tools`・`get_tool`・`compare_tools`・`list_genres`・`list_new_tools`・`search_skills`・`get_skill`・`search_articles`
- 制限：IPアドレスごとに1分60回まで（超えると 429）。検索は1回20件まで。料金は確認日時点なので、申し込む前に公式の料金ページで確かめてください。
- 問い合わせ：[contact@nexai.jp](mailto:contact@nexai.jp) または [お問い合わせフォーム](https://employeestore.app/contact)
- プライバシーポリシー：<https://employeestore.app/privacy>（6. MCPサーバー）

このリポジトリにアプリのコードは入っていません。ライセンス（MIT）の対象は、ここにある設定ファイルと README だけです。
