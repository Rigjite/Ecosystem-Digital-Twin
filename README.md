# Ecosystem Digital Twin by Rigjita Baldanova — Agent Skill

[![tests](https://github.com/Rigjite/Ecosystem-Digital-Twin/actions/workflows/tests.yml/badge.svg)](https://github.com/Rigjite/Ecosystem-Digital-Twin/actions/workflows/tests.yml)
![version 2.8](https://img.shields.io/badge/version-2.8-blue)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-agentskills.io-6f42c1)](https://agentskills.io)
![Python 3.9+, standard library only](https://img.shields.io/badge/python-3.9%2B_stdlib_only-3776AB)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-lightgrey)](LICENSE)
[![Code: Apache 2.0](https://img.shields.io/badge/code-Apache_2.0-blue)](LICENSE-CODE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23751220.svg)](https://doi.org/10.5281/zenodo.23751220)

English | [Русский](README.ru.md)

An [Agent Skill](https://agentskills.io) that lets an AI agent design, build,
audit, and report **digital twins of ecosystems** — ponds and lakes, river
reaches, farmland, air basins, and flora/fauna conservation sites — with the
rules of honest modeling enforced by code, not just written down.

A twin built with this skill mirrors a real place's current state, warns early
when the state degrades, and tests interventions in the model before anyone
touches the real system. It serves two uses, in this order: a **consulting
product** for a client (a farm, a water-body manager, a conservation project,
a municipality) and a **research instrument** for the operator's own science.

Current version: **2.8** (2026-10-28). License: CC BY 4.0 for text and method, Apache-2.0 for code.

The brand name is to be decided by the author; until then the skill is named descriptively, “Ecosystem Digital Twin by Rigjita Baldanova”.

## Ecosystems covered

- **Ponds and lakes.** Water-quality indices (WPI, TSI, HPI), trend tests, and alert bands on the state of the water. Example: Beira Lake, Colombo (real published data — WPI 2.53 dry / 2.38 wet, trial forecast BEIRA-F-001 registered) and the pond eutrophication miniature (synthetic).
- **River reaches.** Flow trends, declared watch levels, and flood warning lead time, checked by historical-event replay. Example: Potomac River at Little Falls (real data) — the replay measured a 2-day warning lead time: an amber alert on 2026-10-12 ahead of the flood peak on 2026-10-14.
- **Wetlands.** Nutrient removal by treatment wetlands and marsh water levels, with the same index and alert machinery. Example: the Everglades treatment wetland + marsh entry (real data).
- **Agricultural land and crop fields.** Soil-moisture watch from open streams (daily, forecast, and historical weather; NDVI from Sentinel-2/Landsat), trait–environment matching against published Ellenberg values, plant functional type shares, and diversity indices. Example: the field soil-moisture miniature (synthetic).
- **Forests.** Fire seasons, logging, and carbon stock, each as its own miniature under the same gates. Examples: Prince Albert FMA fire seasons and carbon stock (Saskatchewan) and British Columbia timber supply areas (logging) — all synthetic.
- **Air basins.** PM2.5 watch with amber/red bands and sustained-breach windows. Example: the Prince George winter PM2.5 miniature (British Columbia, synthetic).
- **Biodiversity and flora–fauna conservation.** Diversity indices (Shannon, Pielou, Clarke–Warwick Δ+), functional-type shares, and trait matching — with sensitive-species coordinates generalized to the 0.1° grid per GBIF practice before anything is shared. Example: Khubsugul lakeshore birds, Mongolia (synthetic records; real IUCN sensitivity categories).
- **Contaminated soils.** Hazard assessment (hazard quotient / hazard index) and the circular-economy Safety Gate: waste or sediment from one ecosystem becomes an input to another only when laboratory verification confirms compliance. The worked proof is the cascade (polluted water body → sludge treatment node → agricultural field); there is no standalone soil gallery miniature yet.
- **Linked multi-ecosystem cascades.** Twin networks in which the output of one ecosystem is the input of the next, with twin-to-twin notifications, trigger–action–response plans, and the Safety Gate on every transfer. Example: the cascade design and the Beira decision arithmetic (the wetland option).
- **Cryosphere and mountain hazards.** Slope displacement by InSAR, glacier velocity and lakes, moraine-dam freeboard, permafrost temperature — the upstream hazard panel for valleys below. Catalogue section §21; no gallery miniature yet.
- **Steppe and natural grassland.** Vegetation composition and PFT shares, stocking rate against carrying capacity, SOC in steppe soils, virgin-steppe conversion, and the SDG 15.3.1 degraded-land composite. Catalogue section §22; no gallery miniature yet.
- **Livestock farms.** Pasture condition, farm N/P nutrient balance, slurry storage and freeboard, manure application, ammonia and methane fluxes. Catalogue section §23; no gallery miniature yet.
- **Peatlands and bogs.** Peat depth and carbon stock, water-table depth in peat, ditch density, Sphagnum cover, rewetting state, peat fire. Catalogue section §24; no gallery miniature yet.
- **Marine and coastal waters.** Sea-surface temperature and marine heatwaves, Degree Heating Weeks and bleaching alerts, salinity gradients, ocean acidity, coral, mangrove and seagrass state, shoreline change. Catalogue section §25; no gallery miniature yet.
- **Urban ecosystems.** Heat-island intensity, impervious-surface share, sewer overflows, green space per capita and accessibility, tree-canopy equity, noise and light exposure, urban metabolism. Catalogue section §26; no gallery miniature yet.
- **Aquaculture.** Dissolved oxygen and ammonia inside the production unit, mortality and disease, feed conversion, effluent nutrient loads, escapes, benthic impact beneath cages. Catalogue section §27; no gallery miniature yet.
- **Desert and arid lands.** Aridity index and seasonal water balance, soil-adjusted vegetation cover read against rainfall, biocrust, salinisation, dust storms, oasis water and grove condition. Catalogue section §28; no gallery miniature yet.
- **Tundra and polar regions.** Vegetation composition and shrubification, active-layer thickness, thermokarst, tundra soil carbon, rain-on-snow icing, caribou and lemming cycles, coastal erosion. Catalogue section §29; no gallery miniature yet.
- **Forest.** Forest extent and net area change, primary and old-growth share, biomass and soil carbon stocks, net carbon flux (sink or source), harvest against the allowable annual cut, forest loss by driver, pest and disease outbreaks, fragmentation, regeneration, deadwood. Catalogue section §30; three gallery miniatures (forest-carbon, forest-fire, forest-logging) already exist.
- **Cropland.** Cropland extent and net area change, rotation diversity and fallow, tillage system, SOC under tillage, irrigation water use and efficiency, salinisation, fertiliser N/P balance and N₂O, pesticide pressure, yield and yield stability, erosion on arable land, field margins, rice-paddy water regime and methane. Catalogue section §31; no gallery miniature yet.
- **Non-peat wetlands and marshes.** Wetland extent and net area change, hydroperiod and water-level regime, salinity regime, vegetation composition, sediment accretion against sea-level rise, nutrient retention, waterbird use, fish nursery function, invasive reed and cattail expansion, drainage and reclamation pressure. Catalogue section §32; no gallery miniature yet.

## Keywords

`digital-twin` · `ecosystem` · `environmental-monitoring` · `water-quality` · `remote-sensing` · `sentinel-2` · `agriculture` · `precision-agriculture` · `biodiversity` · `conservation` · `air-quality` · `agent-skill` · `evidence-based` · `ro-crate`

These are the repository's GitHub topics.

## Why this skill

- **Claims are earned.** A twin is described by a five-level maturity ladder,
  from prototype to decision twin. A build that was never checked against
  observations ships labeled as a prototype, and a forecast must beat
  persistence and climatology on data it was not fitted to.
- **Forecasts are pre-registered.** An append-only, hash-chained registry
  records each forecast before its outcome is knowable and scores it exactly
  as issued — no back-dating, and a correction cannot erase a miss.
- **Every number traces to its evidence.** Deliverables ship as an
  RO-Crate 1.1 package; the build fails if a headline number in the report
  lacks its manifest ID.
- **Nature first, species safe.** Nature-based options are modeled before
  engineered ones, and sensitive species' coordinates are generalized per GBIF
  practice with a 0.1° floor before anything is shared.

## How a build runs

```mermaid
flowchart LR
    P0["0 · Passport<br/>decision, maturity,<br/>ethics and consent"] --> P1["1 · Data, open first<br/>qc_series<br/>evidence_search"]
    P1 --> P2["2 · State model<br/>trend_test"]
    P2 --> P3["3 · Calibration<br/>skill_scores<br/>uncertainty_budget"]
    P3 --> P4["4 · Monitoring<br/>alert_bands<br/>registry"]
    P4 -- "new observations" --> P3
    P4 --> P5["5 · Scenarios<br/>nature-based first"]
    P5 --> G{{"Red-team gate"}}
    G --> P6["6 · Package<br/>build_manifest<br/>generalize_coords"]
```

Each phase names the script that enforces its rule. The full workflow,
domain modules, and quality gates are in [`SKILL.md`](SKILL.md).

## Install

The skill folder must be named `ecosystem-digital-twin` — the `name` in
`SKILL.md` — whatever this repository is called.

- **Claude Code:** `git clone https://github.com/Rigjite/Ecosystem-Digital-Twin ~/.claude/skills/ecosystem-digital-twin`
- **Claude app (claude.ai, desktop, mobile):** download the zip from the
  latest release (the folder inside is already named correctly), or zip the
  folder yourself so that `ecosystem-digital-twin/SKILL.md` sits at the top of
  the archive, and upload it as a custom skill in the app's skills settings.
- **Other Agent Skills clients:** copy the folder into the client's skills
  directory.

Check an install from the skill folder: `python3 tests/check_package.py --strict`.

## Quick start

1. Read [`references/quick-start.md`](references/quick-start.md) — the
   ten-step path for a first or small build.
2. Fill the five forms in [`assets/templates.md`](assets/templates.md) as you
   go: object passport, risk register, trigger–action–response plan, option
   card, forecast registry entry.
3. Keep [`examples/lake-example.md`](examples/lake-example.md) beside you —
   one small lake carried through every form, end to end.

The scripts run anywhere Python 3.9+ does, with no installs. For example,
scoring a calibrated flow model on a declared hold-out period:

```bash
python3 scripts/skill_scores.py continuous flows.csv \
    --obs-col q_obs --sim-col q_sim --train-end 2019-12-31 --thresholds "NSE>=0.5"
```

It prints a JSON record and exits with 3 if the model misses a declared
threshold or fails to beat a naive baseline.

## What's inside

- **Full build cycle (Phases 0–6):** object passport and decision framing →
  open-first data inventory → state model → calibration and validation →
  monitoring, assimilation, and standing verification → improvement
  scenarios → deliverable as a provenance package.
- **A tiered indicator catalogue** (413 rows in 29 sections: 397 indicator
  entries and 16 cross-references; 17 thematic sections, from climate drivers
  and the hydrometric panel to sanitary microbiology, fauna by taxon, and
  pressure–response indicators, plus 12 ecosystem sections, from cryosphere to
  non-peat wetlands), each with a tier and a named threshold anchor.
- **An evidence layer** routed across PubMed / PMC, Europe PMC, OpenAlex,
  Crossref, and regional-language sources: standards first, abstracts screen,
  full text decides, transferability is checked.
- **Analytics and anticipation:** historical data rescue with a bias and
  breaks register, pattern analysis, an event catalogue, event-based forecast
  validation, a risk register, and pre-agreed trigger–action–response plans.
- **Uncertainty and proof of effect:** computed uncertainty budgets, value of
  information, the forecast registry, and a counterfactual "no-action" twin
  that measures what an implemented measure actually changed.
- **Governed multi-agent work:** three orchestration tiers, written task
  contracts, and an independent red team at design, calibration, and delivery.
  When the council runs on other developers' models through a router, one
  host runs the scripts and the council receives only capped summaries — it
  argues over verified numbers, never computes them, and never sits in the
  alert path.

### Scripts

| Script | Phase | What it enforces |
|---|---|---|
| `scripts/fetch_satellite.py` | 1 | Satellite scene search on the Planetary Computer or Copernicus Data Space STAC (Sentinel-2, Landsat, Sentinel-1) with optional NDVI; a dated manifest and a virtual-sensor registration; a failure is loud, never silent |
| `scripts/qc_series.py` | 1 | Data quality gate: range, rate, stuck sensor, duplicates, gaps, neighbor station, change point; flags only, never edits |
| `scripts/evidence_search.py` | 1–5 | Literature retrieval across PubMed, Europe PMC, OpenAlex, Crossref; normalized JSON |
| `scripts/trend_test.py` | 1–2 | Mann–Kendall / Sen slope per segment between registered breaks; seasonal Kendall; Hamed–Rao correction for autocorrelation |
| `scripts/skill_scores.py` | 3–4 | Declared hold-out, horizon-matched naive baselines, NSE/KGE/RMSE, POD/FAR/CSI, Brier with reliability |
| `scripts/uncertainty_budget.py` | 3 | Uncertainty budget by source from ensembles; an interval only from a joint ensemble |
| `scripts/alert_bands.py` | 4 | Amber/red bands with named anchors and sustained-breach windows |
| `scripts/registry.py` | 3–4 | Append-only, hash-chained forecast registry; scores forecasts exactly as issued |
| `scripts/generalize_coords.py` | all | Sensitive-species coordinate generalization (GBIF categories, 0.1° floor) with a pre-sharing check |
| `scripts/build_manifest.py` | 6 | RO-Crate 1.1 provenance package; every headline number traced and cited |
| `scripts/drift.py` | 2 | Lagrangian drift and connectivity between sites: per-zone arrivals, connectivity fraction, median travel hours |
| `scripts/diversity.py` | 2 | Diversity indices (Shannon, Pielou, Clarke–Warwick Δ+) and plant functional type shares |
| `scripts/trait_match.py` | 2 | Trait–environment matching against published Ellenberg values, with the "indifferent" rule |
| `scripts/sensitivity_screen.py` | 3 | Sensitivity-first calibration: perturb each model parameter one at a time, rank by change; calibrate only the influential ones |
| `scripts/mismatch.py` | 3–4 | Mismatch register (the learning log): extent, misses, false alarms, each with a recorded cause |
| `scripts/forecast_bulletin.py` | 4 | Daily forecast bulletin: one dated page with observed vs forecast value, watch status, and the scoring date |
| `scripts/scenario_generate.py` | 5 | Stochastic scenario generator: seeded driver series with fitted mean, SD, lag-1 autocorrelation, and breach share |

<details>
<summary>Package structure</summary>

| Path | Contents |
|---|---|
| `SKILL.md` | The skill itself: rules, phases, domain modules, script table, quality gates |
| `references/quick-start.md` | The one-page execution path and file map |
| `references/indicators.md` | The tiered indicator catalogue and threshold anchors |
| `references/data-sources.md` | Open-first data sources and interoperability standards (SensorThings, WaterML 2.0, Darwin Core, EML, STAC, CF, RO-Crate) |
| `references/evidence-sources.md` | Literature platform routing, query protocol, evidence hierarchy |
| `references/analytics-forecasting.md` | Historical data rescue, patterns, event catalogue, forecasting, risk register, preventive plans |
| `references/uncertainty-decision.md` | Quantitative uncertainty, value of information, forecast registry, counterfactual twin |
| `references/orchestration.md` | Multi-agent tiers, role contracts, independence rules, red-team gates |
| `references/scenarios.md` | Scenario library for improvement modeling |
| `references/world-practice.md` | The world practice the design builds on (Destination Earth, BioDT, EU Digital Twin of the Ocean, Delft-FEWS, Wageningen farm twins) |
| `assets/templates.md` | The five fillable forms |
| `examples/lake-example.md` | A worked miniature build (all values illustrative) |
| `examples/open-series-demo.md`, `examples/open_series_demo.py` | The core run on three public series (Nile, Lake Huron, Mauna Loa CO2) — real, reproducible results |
| `examples/beira/` | Worked example on a real lake (Beira Lake, Colombo) from published data only: state vs thresholds, cross-check with independent studies, a source check, decision arithmetic for wetlands, value of a sludge analysis, a registered trial forecast, and the data gaps |
| `scripts/` | The calculation toolkit above |
| `tests/test_scripts.py`, `tests/check_package.py` | Unit and end-to-end tests of the scripts; the package lint |
| `tests/TESTS.md` | Behavioral and automated tests (T1–T100), traceability table, run log |
| `CHANGELOG.md`, `CITATION.cff` | Version history; citation metadata |

</details>

## Status and evaluation

- **Automated:** 347 unit and end-to-end tests plus the package lint run on
  every push (see the tests badge). Run them locally with
  `python3 -m unittest discover -s tests` and `python3 tests/check_package.py`.
- **Evaluation history:** every round, its scores, and the defects found and
  fixed are logged in [`tests/TESTS.md`](tests/TESTS.md).
- **Scope:** the skill builds and runs the twin's evidence, validation,
  and provenance layers: data quality, model admission against naive
  benchmarks, pre-registered forecasts, safety gates, and RO-Crate
  packages. It does not yet ship a process model with data assimilation; that core is planned for
  version 2.9.
- **Not yet done:** the behavioral tests have not been run on a live water
  body or site. That pilot is the next milestone, and the run log says so.

## Roadmap

- Pilot build on a real water body with open data; run the behavioral tests
  live and publish the run log.
- Version 2.9: a process-model core with data assimilation (ensemble
  Kalman filter or particle filter); a gate-threshold check script with
  the threshold hash-chained in the forecast registry; a bootstrap
  interval for SS_RMSE; a deseasonalised drift test.
- Data-access helpers: GBIF downloads with citable DOIs.
- Export of the forecast registry in the Ecological Forecasting Initiative
  output and metadata standard.

Issues and suggestions are welcome.

## Citation

Use GitHub's **Cite this repository** button (from [`CITATION.cff`](CITATION.cff)), or:

Baldanova, R. (2026). *Ecosystem Digital Twin by Rigjita Baldanova — Agent Skill* (v2.8).
<https://github.com/Rigjite/Ecosystem-Digital-Twin>\
DOI: [10.5281/zenodo.23751220](https://doi.org/10.5281/zenodo.23751220)

## License

The skill is dual-licensed by content type:

- **Text and method** — `SKILL.md`, `SKILL.ru.md`, the `references/` and
  `assets/` folders, the README files, and the documentation and data in
  `examples/`: CC BY 4.0, see [`LICENSE`](LICENSE). You may reuse and adapt
  them with attribution.
- **Code** — the Python files in `scripts/`, `tests/` and `examples/`, and
  the CI workflow in `.github/workflows/`: Apache License 2.0, see
  [`LICENSE-CODE`](LICENSE-CODE). You may use, modify and redistribute it,
  including commercially, under its terms (keep the licence and notices;
  it includes a patent grant).

## Author

Rigjita Baldanova — ORCID: <https://orcid.org/0009-0009-7891-7007>
