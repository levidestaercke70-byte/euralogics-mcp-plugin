---
name: euralogics-planning
description: Bedien de Euralogics-planning via de MCP-connector — orders bekijken/aanmaken/bijwerken, een dag plannen, routes opvragen en planning-regels beheren. Gebruik deze skill telkens een gebruiker via de Euralogics-connector vraagt om orders, routes, laadbladen, een planning-run of regels. Beschrijft de echte tool-namen, de juiste volgorde om een dag te plannen, het terugdraai-pad (undo), en de veiligheidsregel om destructieve of definitieve acties eerst te bevestigen.
---

# Euralogics-planning via de MCP-connector

Deze skill helpt je de Euralogics-planning te bedienen via de `euralogics`
MCP-connector. De connector is **per gebruiker ingelogd en strikt per klant
afgeschermd**: je ziet en wijzigt uitsluitend de data van de gekoppelde klant
(tenant). De tenant zit in het login-token — je hoeft (en kunt) hem nooit als
argument meegeven.

## Veiligheidsregel (altijd toepassen)

**Bevestig destructieve of definitieve acties altijd eerst bij de gebruiker** voor
je ze uitvoert. Concreet:

- **Verwijderen** — `delete_order`, `delete_shipment`, `delete_planning_rule`:
  niet omkeerbaar via `undo`. Vraag bevestiging en noem expliciet wat je gaat
  verwijderen.
- **Een dag wissen / herplannen** — een nieuwe `plan_day` vervangt de bestaande
  planning van die dag. Bevestig de datum vóór je start.
- **Een week herplannen** — `plan_week` met modus `recompute_all` (de default)
  wist de bestaande concept-ritten op de gekozen dagen al bij de start.
  Bevestig het venster én de modus vóór je start; gebruik `freeze_insert` of
  `freeze_free` om bestaande ritten te sparen.
- **Definitief bevestigen** — bevestigen naar Business Central is onomkeerbaar en
  wordt als definitief gelogd. Doe dit nooit zonder expliciete vraag.

Omkeerbare wijzigingen (`update_order`, `upsert_planning_rule` op een bestaande
regel, route lock/unlock) kun je terugdraaien met `undo` op basis van de `auditId`
die de actie teruggaf — maar communiceer ze toch duidelijk.

## De echte tools

**Orders & zendingen**
- `list_orders` — orders opvragen (filter op datum, status, klant, limiet).
- `create_order` — nieuwe leverorder (adres wordt gegeocodeerd). Optioneel
  `serviceTimeMinutes`: vaste servicetijd ter plaatse (bv. installaties) die de
  automatische berekening (basistijd chauffeur + per-m³ × volume) overschrijft;
  weglaten = automatisch. Terug met `delete_order`.
- `update_order` — eenvoudige order-velden bijwerken (o.a. `serviceTimeMinutes`;
  `null` zet terug op automatisch). Omkeerbaar via `undo`.
- `delete_order` — order(s) verwijderen. **Niet omkeerbaar — eerst bevestigen.**
- `split_order` / `split_batch` — te grote order(s) splitsen. Terug met `unmerge_order`.
- `unmerge_order` — een split ongedaan maken.
- `geocode_missing_orders` — adressen zonder coördinaten geocoden (idempotent).
- `synthesize_order_articles` — fallback-artikel voor orders zonder artikelen.
- `update_order_articles` — volledige artikellijst van een order vervangen.
- `create_shipment` / `update_shipment` / `delete_shipment` / `check_shipment_feasibility`.

**Planning draaien (async)**
- `plan_day` — start een planning-run voor een datum en **blokkeert niet**: geeft
  direct een `runId` terug.
- `plan_week` — start een **weekplanning**: één berekening die orders zonder
  leverdatum over een `[from, to]`-venster verdeelt (max 14 dagen) én orders mét
  leverdatum vastgepind op hun dag meeplant. Optioneel: `enabledDays` (zonder =
  alle vensterdagen), `mode` (`recompute_all` default / `freeze_insert` /
  `freeze_free`), `driverChoice` (per dag `{ "mode": "vrp" }` of
  `{ "mode": "manual", "vehicleIds": [...], "topUp": true }`),
  `excludedOrderIds` en `allowOverflowOrderIds` (te grote orders tóch inplannen
  als volle truck). Gepubliceerde dagen worden automatisch overgeslagen. Geeft
  direct een `runId` terug.
- `get_week_summary` — week-overzicht van een voltooide `plan_week`-run: per dag
  ritten/orders/volume/chauffeurs + de orders die nergens geplaatst raakten.
- `get_run_status` — volg de run op met de `runId` tot `done`.
- `cancel_run` / `retry_run` — een run annuleren of opnieuw proberen.

**Routes**
- `list_routes` — alle routes van een planning-dag.
- `get_route` — één route + zijn stops (parameters: `routeId`, `date`).

**Regels & instellingen**
- `list_planning_rules` / `get_planning_rule` — regels opvragen.
- `upsert_planning_rule` — een regel aanmaken (laat `id` leeg) of bijwerken (geef
  `id` mee). Bijwerken is omkeerbaar via `undo`; een nieuw aangemaakte regel
  verwijder je met `delete_planning_rule`.
- `delete_planning_rule` — een regel verwijderen. **Niet omkeerbaar — eerst bevestigen.**
- `planning_rule_field_values` — type-ahead-suggesties (adressen/klantnamen).
- `get_retour_rules` — retour-/zending-instellingen opvragen.

**Algemeen**
- `whoami` — toont de ingelogde gebruiker + gekoppelde klant.
- `undo` — draait een eerder uitgevoerde, omkeerbare actie terug (op `auditId`).

## Een dag plannen — de juiste volgorde

1. `list_orders` (datum) om te zien wat er op de dag staat.
2. `geocode_missing_orders` als er orders zonder coördinaten zijn — anders vallen
   ze uit de planning.
3. `plan_day` met de datum (geen overrides = de live UI-instellingen). Bewaar de
   `runId`.
4. `get_run_status` herhaaldelijk tot `done` is `true`.
5. `list_routes` (zelfde datum) voor een korte samenvatting: aantal routes, stops,
   eventuele niet-geplande orders.

Wacht nooit "synchroon" op een run binnen één tool-call — `plan_day` geeft meteen
terug; jij volgt zelf op met `get_run_status`.

## Een week plannen — de juiste volgorde

1. Bevestig bij de gebruiker het venster (`from`/`to`) en — als er al concept-
   ritten in die dagen staan — de modus (herrekenen / bevriezen+invoegen /
   volledig bevriezen).
2. `geocode_missing_orders` als er orders zonder coördinaten zijn — die slaat
   de weekplanning anders over.
3. `plan_week` met het venster (+ optionele `enabledDays`, `driverChoice`,
   `excludedOrderIds`, `allowOverflowOrderIds`). Bewaar de `runId`. Meld het
   aan de gebruiker als de response gepubliceerde dagen heeft overgeslagen.
4. `get_run_status` herhaaldelijk tot de run klaar is.
5. `get_week_summary` (met de `runId`) voor het resultaat: per dag het aantal
   ritten, orders en volume, plus de orders die niet geplaatst raakten —
   rapporteer die laatste altijd expliciet.
