# GymDay MCP Server (`https://gymday.fit/mcp`)

Official documentation, registry manifest (`server.json`), and connection examples for the **[GymDay](https://gymday.fit/)** remote MCP server.

**GymDay** is a free strength-training workout log for iPhone (offline-first, no account required) and web — no subscription, no ads, full data export anytime.

- **Website:** https://gymday.fit/
- **MCP Guide (EN):** https://gymday.fit/mcp-assistant/
- **MCP Guide (RU):** https://gymday.fit/ru/mcp-assistant/
- **iPhone App:** https://gymday.fit/iphone-app/
- **Remote MCP Endpoint (Streamable HTTP):** `https://gymday.fit/mcp`

## What the MCP Assistant Can Do

Connect your GymDay account to **Claude** or **ChatGPT** and ask right in chat:

- *"Chart my bench press progress for the last six months"*
- *"Log today's workout: squat 3x5 at 225 lb"*
- *"Log bodyweight 181.6 lb this morning"*
- *"Show my current workout plan and recent personal records"*

## Authentication & Permissions (OAuth 2.1)

The server uses standard MCP OAuth discovery (`/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`).
Unauthenticated requests receive a compliant `401` with `WWW-Authenticate: Bearer`.

Supported scopes:
- `gymday.health` — server health and connection checks
- `gymday.read` — read exercises, workout history, plans, and progress (read-only by default)
- `gymday.write` — record sets, workouts, and bodyweight (requires explicit user approval)

You can disconnect or revoke access at any time from your GymDay account settings.

## Quick Connect

### Claude & ChatGPT (Remote MCP Connector)
1. Open your assistant's **Connectors / MCP** settings.
2. Add a custom remote MCP server with URL:
   ```text
   https://gymday.fit/mcp
   ```
3. Complete the OAuth sign-in flow and choose read-only or read+write permissions.

### Claude Code CLI
```bash
claude mcp add --transport http gymday https://gymday.fit/mcp
```

---

## По-русски

**GymDay** ([https://gymday.fit/ru/](https://gymday.fit/ru/)) — бесплатный дневник силовых тренировок без подписок и рекламы (офлайн-приложение для iPhone и веб-версия).

Удалённый MCP-сервер **`https://gymday.fit/mcp`** подключается к **Claude** и **ChatGPT** через OAuth (`read-only` по умолчанию; запись подходов и веса тела только с вашего разрешения). Подробная инструкция: [https://gymday.fit/ru/mcp-assistant/](https://gymday.fit/ru/mcp-assistant/).
