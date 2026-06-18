# Euralogics MCP-plugin

Publieke Claude-plugin (marketplace) voor de **Euralogics planning-connector**.
Geeft Claude — in Claude Code, Claude Desktop of claude.ai — toegang tot de
Euralogics-planning via een MCP-server, per gebruiker ingelogd en afgeschermd
per klant.

> De applicatie-broncode is privé. Dit repo bevat **enkel de plugin**: de
> connector-koppeling, documentatie en een skill. Geen app-code, geen secrets.

## Installeren (Claude Code)

```
/plugin marketplace add levidestaercke70-byte/euralogics-mcp-plugin
/plugin install euralogics-mcp@euralogics-marketplace
```

Of voeg de connector los toe in Claude Desktop / claude.ai
(Custom connector → `https://euralogics.com/api/mcp`).

Details: [`euralogics-mcp/README.md`](euralogics-mcp/README.md).

## Inhoud

- `euralogics-mcp/` — de plugin (manifest, MCP-connector-config, skill).
- `.claude-plugin/marketplace.json` — de marktplaats-vermelding.

## Licentie

Proprietary — zie [LICENSE](LICENSE). Connectie vereist een geldig
Euralogics-account.
