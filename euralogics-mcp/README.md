# Euralogics MCP-connector (Claude-plugin)

Laat Claude de Euralogics-planning bedienen: orders, routes, planning draaien en
bijsturen — alles wat een menselijke planner doet, en meer. Per gebruiker
ingelogd, afgeschermd per klant.

## Installeren — Claude Code (plugin)

1. Voeg de marktplaats toe en installeer de plugin:
   - `/plugin marketplace add levidestaercke70-byte/euralogics-mcp-plugin`
   - `/plugin install euralogics-mcp@euralogics-marketplace`
2. De connector `euralogics` verschijnt. Bij het eerste gebruik opent een
   Euralogics-loginscherm.
3. Log in met je Euralogics-account → keur "Toegang verlenen" goed.
4. Klaar. Vraag bv.: "Welke routes staan er morgen gepland?"

Handmatig zonder marketplace:
`claude mcp add --transport http euralogics https://euralogics.com/api/mcp`

## Installeren — Claude Desktop / claude.ai (connector)

1. Instellingen → Connectors → **Custom connector toevoegen**.
2. Plak de URL: `https://euralogics.com/api/mcp`.
3. Doorloop de login + toestemming. De connector staat daarna op "connected".

## Wat kan de connector

Een vaste set tools voor de dagelijkse planning. Een greep:

- **Orders & zendingen** — `list_orders`, `create_order`, `update_order`,
  `delete_order`, `split_order`, `geocode_missing_orders`, `create_shipment`, …
- **Planning draaien** — `plan_day` (start een planning-run en blokkeert niet),
  `get_run_status`, `cancel_run`, `retry_run`.
- **Routes** — `list_routes`, `get_route`, `resequence_stops`, `lock_route`, …
- **Regels & uitzonderingen** — `list_planning_rules`, `upsert_planning_rule`,
  `list_exceptions`, `replan_exception`, …
- **Terugdraaien** — `undo` draait een eerder uitgevoerde, omkeerbare actie terug.

## Veiligheid

- Je sleutel is **per gebruiker** en **afgeschermd per klant** (per-gebruiker
  tokens + database-afscherming via RLS): je werkt uitsluitend met je eigen
  klant-data.
- Elke actie wordt gelogd. Omkeerbare acties kun je terugdraaien met `undo`;
  onomkeerbare of definitieve acties (bevestigen naar Business Central,
  verwijderen, een dag wissen) worden als zodanig gemarkeerd en bevestig je eerst.
- Een koppeling trek je in via je Euralogics-account → Beveiliging → Gekoppelde apps.

## Support

Vragen of een koppeling intrekken: euralogics.com.
