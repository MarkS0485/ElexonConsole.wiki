# Screens


Number keys 1-8 switch screens and `?` opens the glossary (plain English to Elexon dataset names); arrows, PgUp/PgDn, Home/End move; Enter drills in; Esc goes back. `q` quit, `r` refresh
now, `t` tag now. Every screen shows its as-of time and source. Text is truncated with an ellipsis, never wrapped.

| Screen | Contents | Endpoints (under https://data.elexon.co.uk/bmrs/api/v1) |
|---|---|---|
| 1 Dashboard | frequency, generation mix, balancing, wind curtailment, demand and price, live acceptance ticker, margin and notices | `system/frequency` (15 s), `datasets/BOALF/stream` (15 s), `balancing/settlement/acceptance/volumes/all/{offer\|bid}/{date}/{period}` (60 s), `datasets/FUELINST`, `demand/outturn`, `balancing/settlement/system-prices/{date}[/{period}]`, `datasets/SYSWARN` (30 s), `forecast/system/loss-of-load`, `forecast/margin/daily`, `reference/bmunits/all` |
| 2 Assets | generation BM units from the reference list; `f` cycles fuel, `/` searches, `c` clears; PN, MEL, MIL now and acceptances today. Enter opens a unit: PN trace, BOALF acceptances with direction, settled BOAV volumes, BOD prices for the current period, MEL/MIL | `reference/bmunits/all`, `balancing/physical/all?dataset=PN` (60 s), `datasets/MELS/stream` and `datasets/MILS/stream` (5 min), per unit on demand and cached 60 s: `balancing/physical`, `balancing/bid-offer`, `datasets/MELS`, `datasets/MILS` |
| 3 Markets | MID price and volume per provider, system sell/buy price and NIV per period, three bar charts | `balancing/pricing/market-index`, `balancing/settlement/system-prices/{date}` |
| 4 Settlement | per-period table: SSP, SBP, NIV, offer/bid BOAV totals, DISBSAD count/cost/volume, NETBSAD volume adjustments, acceptance counts; Enter drills into a period's acceptances; `[` and `]` change day | `.../system-prices`, `.../acceptance/volumes/all/...`, `datasets/DISBSAD/stream`, `datasets/NETBSAD/stream`, `datasets/BOALF/stream` |
| 5 Grid | Elexon's reference structure only: fuel types (BMU counts, capacities), interconnectors and BM units carrying an interconnectorId, GSP groups, lead parties, BMU type codes and id prefixes. No maps, no topology. The spec gives no definitions for type codes, so none are shown | `reference/bmunits/all`, `reference/interconnectors/all` |
| 6 Notices | today's SYSWARN in full, REMIT unavailability messages (latest 40 of the last 24 h), LOLPDRM and daily margin in full | `datasets/SYSWARN`, `remit/list/by-publish`, `remit?messageId=..`, `forecast/system/loss-of-load`, `forecast/margin/daily` |

Fetches are incremental from the newest record seen, with an overlap, de-duplicated on the exact published JSON text.
A failed refresh keeps the last good data (grey) and shows the error; 429/5xx are retried with exponential backoff.
Settlement time is UK local (Europe/London): period = 1 + minutes since local midnight / 30, so 46/50 periods on
clock-change days.

How numbers are computed: acceptances are distinct (BM unit, acceptanceNumber) with acceptanceTime since UK-local
midnight. Offer/bid direction and volumes come from BOAV (offer is +, bid is -). "Level change" is levelTo minus
levelFrom as published. Wind curtailment is the sum of BOAV bid volume for BM units whose Elexon reference fuel type is
WIND (volume only, no cost).

## More screens and gauges

* **[7] Gauges**: twelve dials, meters and lamps built from published values: frequency dial, rate of change of frequency
  (15 s data), generation donut, low-carbon share (wind, nuclear, hydro and biomass are counted, listed on screen), interconnector
  balance bar, balancing activity speedometer against today's average, system price and demand against today's range, margin lamp
  (rule printed on screen), time in the normal frequency band, inertia estimate, prices and imbalance. The best of them are also on the dashboard.
* **[8] Per meter**: published money values divided by an assumed number of household meters
  (`--meters`, default 27,000,000). Items: indicative cashflows for accepted offers and bids (from `balancing/settlement/indicative/cashflows/all/...`),
  wind farms' bids, other balancing adjustments (DISBSAD cost), NETBSAD price adjustments, and two plain arithmetic lines (net imbalance x system sell price;
  market index price x national demand x 0.5 h). Each shows total, per meter today, per half-hour, and simple projections (today's average x half-hours in a
  day, x 30, x 365; not forecasts). Charts: net cashflow per half-hour, running total per meter, balancing cost per MWh of demand; plus the largest net
  receivers and payers by unit and the largest single cashflows. Cashflow signs are as Elexon publishes them. Not published, so not shown:
  an imbalance cashflow and a constraint cost.
* **Transmission inertia (dashboard and gauges)**: the one calculated estimate in the app, labelled "Estimate (GridGlass method)". For each spinning fuel,
  H x MW / 0.9 / 1000, summed, in GVA·s, with H in seconds: nuclear 4.5, coal 4.0, gas CCGT 5.0, gas OCGT 3.0, biomass 4.0, hydro 3.0, pumped storage 3.0;
  wind, oil, other and interconnectors count as zero. Ported from GridGlass `Models/FuelMix.cs` lines 22-27, 59 and 73-74 and `Models/Fuels.cs` lines 22-48.
* Every chart has a labelled Y scale with units (max, mid, min) and an X axis of times; money is shown as £ (for example £84.20/MWh, -£12.50/MWh,
  £1.23m). CSV exports name money columns with units (for example `price_gbp_per_mwh`, `cost_gbp`) and keep the values numeric.
