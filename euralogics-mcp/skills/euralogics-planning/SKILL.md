---
name: euralogics-planning
description: Bedien de Euralogics-planning via de MCP-connector — orders bekijken/aanmaken/bijwerken, een dag plannen, routes opvragen, planning-regels beheren en mails regelen (laadplan, vrije-tekst mails naar chauffeurs/klanten, inplannen/annuleren, templates & branding). Gebruik deze skill telkens een gebruiker via de Euralogics-connector vraagt om orders, routes, laadbladen, een planning-run, regels of e-mails. Beschrijft de echte tool-namen, de juiste volgorde om een dag te plannen, het terugdraai-pad (undo), en de veiligheidsregel om destructieve of definitieve acties eerst te bevestigen.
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
- **Echte e-mails** — `send_warehouse_loadplan` en `send_custom_mail` versturen
  een échte mail (geen undo). Toon vóór het versturen altijd de ontvanger(s),
  het onderwerp en (bij een vrije mail) de tekst, en wacht op akkoord. Krijg je
  `confirmation_required` terug (onbekend adres), toon dan de volledige mail en
  stuur het `confirmToken` **nooit** door zonder dat de gebruiker expliciet
  bevestigde.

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

**Mails**
- `get_mail_config` / `set_mail_config` — de mail-instellingen (per mailtype:
  aan/uit, timing, ontvangers, plus branding/templates) lezen en volledig
  vervangen. Lees altijd eerst; het antwoord van `set` bevat `previous` voor
  herstel.
- `send_warehouse_loadplan` — het magazijn-laadplan van een gepubliceerde dag
  (opnieuw) mailen. **Echte mail — eerst bevestigen.** Idempotent zonder
  `force`.
- `send_custom_mail` — een zelf opgestelde mail (onderwerp + platte tekst) in de
  huisstijl van de klant. **Echte mail — eerst bevestigen.** Gekende contacten
  (chauffeurs, klant-contacten, mail-instellingen) vertrekken direct; een
  onbekend adres geeft eerst `confirmation_required` terug → toon de gebruiker
  de volledige mail, vraag expliciet akkoord en roep opnieuw aan met het
  `confirmToken` en exact dezelfde inhoud. Optioneel `scheduledAt`
  ("YYYY-MM-DD HH:MM", Belgische tijd, max 60 dagen vooruit) om de mail in te
  plannen. Daglimiet: standaard 20 vrije mails per dag per klant.
- `list_mail_outbox` — het maillog + de nog geplande mails (filter op status of
  mailtype); hier vind je ook het `outboxId` van een geplande mail.
- `cancel_scheduled_mail` — een nog niet vertrokken (geplande) mail annuleren.
  De inhoud blijft in het log staan; opnieuw versturen kan met een nieuwe
  `send_custom_mail`.
- `get_mail_templates` / `set_mail_templates` — de tekst-overrides per mailtype
  (onderwerp/intro/afsluiting, met `{variabelen}`) en de gedeelde branding
  (logo, accentkleur, ondertekening) lezen en gericht wijzigen. Enkel de
  meegegeven velden wijzigen; `null` zet een veld terug naar de standaard;
  `previous` in het antwoord dient voor herstel.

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

## Een vrije mail sturen — de juiste volgorde

1. Zoek het adres op in het systeem (bv. de chauffeur via de planning, of het
   order-contact) in plaats van het te raden.
2. Stel onderwerp + tekst op en **toon ze aan de gebruiker** samen met de
   ontvanger(s) en het eventuele verzendmoment; wacht op akkoord.
3. `send_custom_mail` — direct, of met `scheduledAt` om in te plannen.
4. Krijg je `confirmation_required` (onbekend adres): toon de mail nogmaals
   integraal, vraag expliciet akkoord en herhaal de aanroep met het
   `confirmToken` en exact dezelfde inhoud (token vervalt na 15 minuten).
5. Een geplande mail volg je op via `list_mail_outbox` (status `scheduled`) en
   annuleer je zo nodig met `cancel_scheduled_mail`.
