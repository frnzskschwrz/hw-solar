---
title: Sources and provenance
updated: 2026-11-29
status: living document
tags:
  - provenance
  - sources
---

# Sources and provenance

This is the project's source register. It records **where each piece of
information came from**, so that setup decisions, validation rules, and future
article claims can be traced back to a primary source.

Two rules:

1. Every external claim, number, or configuration instruction gets an entry
   here with a URL or local path and an access date.
2. **No dataset has been supplied or scraped yet.** Do not fill the data
   section from memory, secondary commentary, or an unsourced figure.

## Source register

| ID | Type | Source | Location | Used for | Accessed |
| -- | ---- | ------ | -------- | -------- | -------- |
| U1 | User instruction | Project brief and constraints | This conversation, 2026-11-28 to 2026-11-29 | Scaffold only / no scraping; default folder structure; `uv`; Austria solar-market visualisation; explicit-instruction-only working style | 2026-11-29 |
| U2 | User instruction | `fact-check-data` skill text | Supplied verbatim by the user in this conversation | Validation stages, status vocabulary (`PASS`/`FAIL`/`UNVERIFIED`/`N/A`), manual-verification rule | 2026-11-28 |
| O1 | Official documentation | OpenCode — Skills | <https://opencode.ai/docs/skills> | Where skills are discovered; `.opencode/skills/<id>/SKILL.md`; path-derived IDs | 2026-11-29 |
| O2 | Official documentation | OpenCode — Config | <https://opencode.ai/docs/config> | Configuration locations and precedence; separation of project config from CLI settings | 2026-11-29 |
| O3 | Official documentation | OpenCode — Models | <https://opencode.ai/docs/models> | Reasoning variants, `reasoningField`, and why a model may emit no thinking blocks | 2026-11-29 |
| O4 | Official documentation | OpenCode — CLI settings | <https://opencode.ai/docs/cli/config> | `session.thinking` (`show`/`hide`), global `cli.json` location, live reload, `mini.thinking` | 2026-11-29 |
| O5 | Official documentation | OpenCode — Keybinds | <https://opencode.ai/docs/cli/keybinds> | `session.toggle.thinking` exists and defaults to `none` | 2026-11-29 |
| T1 | Official documentation | uv — Installation | <https://docs.astral.sh/uv/getting-started/installation/> | `brew install uv` as a supported installation method | 2026-11-29 |
| E1 | Local observation | Shell environment checks | Commands in "Local environment observations" below | Installed tool versions and paths; absence of `cli.json` | 2026-11-29 |

## What each source supports

### U1 — Project constraints

- Build scaffolding first; do not scrape until explicitly told.
- Do only what is explicitly requested, when it is requested.
- Default top-level targets: `docs/`, `agent-work/`, `data/`, `scripts/`,
  `scripts/tests/` (nesting still to be confirmed), `AGENTS.md`, `README.md`.
- Use `uv` as the package manager.
- Eventual deliverable: one visualisation for an Austria solar-market article,
  using data and instructions the user will supply.

### U2 — Fact-check method

The skill defines the validation order used by
`src/solar_scraper/validate/` (when implemented):

1. Provenance.
2. Control totals.
3. Types, categories, missing values, sentinels, units.
4. Numeric distributions and outliers.
5. String normalisation and formats.
6. Duplicate/empty rows and actual row count.
7. Mostly-empty columns, sums, and logical rules.
8. Independent human verification of a random sample; the agent's own review
   does not count.

The skill text was supplied in chat. It is not yet installed at
`.opencode/skills/fact-check-data/SKILL.md`, even though `AGENTS.md` refers to
that path. Treat the chat text as the current authority until the file exists.

### O1 — Skill discovery

Skills are discovered from `.opencode/skills/` in the project and from global
compatibility directories. A directory containing `SKILL.md` is one skill, and
the directory name determines the skill ID. This is why a future local copy
must live at `.opencode/skills/fact-check-data/SKILL.md` to have the ID
`fact-check-data`.

### O2 — OpenCode configuration

Project/server configuration (`opencode.json` or `opencode.jsonc`) is separate
from terminal client settings. Configuration files are discovered from the
current directory upward. The docs warn that deprecated V1 fields may still be
accepted by the schema but should not be recommended.

### O3 — Reasoning and thinking traces

Models may stream reasoning in a `reasoning`, `reasoning_content`, or
`reasoning_text` field. Some models expose reasoning-effort variants. A
visibility setting only reveals reasoning that the model actually emits; it
does not make a non-reasoning model produce it.

### O4 — `session.thinking`

The terminal setting is:

```json
{
  "session": {
    "thinking": "show"
  }
}
```

It lives in the single global file `~/.config/opencode/cli.json` (or
`$XDG_CONFIG_HOME/opencode/cli.json`). There is no project-local CLI settings
file. Valid edits reload while the TUI is running. `opencode mini` uses the
separate `mini.thinking` key.

### O5 — Toggle keybind

`session.toggle.thinking` is a valid command ID with default `none`, so there
is no built-in shortcut. A user-defined binding is required to toggle thinking
blocks at runtime.

### T1 — uv installation

The official installation page lists Homebrew as a supported method:

```sh
brew install uv
```

Homebrew places the binary at `/opt/homebrew/bin/uv` on this machine.

## Local environment observations

These are direct observations, not external claims.

| Observation | Result | Command |
| ----------- | ------ | ------- |
| uv installed | `uv 0.13.10 (Homebrew 2026-11-24 aarch64-apple-darwin)` at `/opt/homebrew/bin/uv` | `command -v uv && uv --version` |
| Python | `3.12.4` | `python3 --version` |
| Git | `2.39.5 (Apple Git-154)` | `git --version` |
| Homebrew present | `/opt/homebrew/bin/brew` | `command -v brew` |
| `XDG_CONFIG_HOME` | unset | `echo "$XDG_CONFIG_HOME"` |
| `cli.json` | missing at `/Users/franziskaschwarz/.config/opencode/cli.json` | `test -f ...` |

## Data sources

On 2026-11-29 the user supplied one study. Its Tables 1 and 2 supply the
values; Eurostat NUTS-3 boundaries supply the map geometry. No web scraping has
been performed.

| Dataset | Publisher / author | URL or file | Retrieved | Licence / terms | Used for | Notes |
| ------- | ------------------ | ----------- | --------- | --------------- | -------- | ----- |
| Battery storage power by region, 2030 (Table 1) | APG; PV Austria (Bundesverband Photovoltaik Austria); TU Graz; d-fine | <https://pvbaustria.at/wp-content/uploads/Flexibilitaets_und_Speicherbedarf_im_AT_Energiesystem_APG_PV-Austria_TU-Graz_d-fine.pdf> | 2026-11-29 | © d-fine GmbH; reuse terms not stated in the document | Household, commercial, and large-scale battery power in MW for 10 regions; total 5,075 MW | PDF p. 30. Same local copy and SHA-256 as the 2040 table. |
| Battery storage power by region, 2040 (Table 2) | APG; PV Austria (Bundesverband Photovoltaik Austria); TU Graz; d-fine | <https://pvbaustria.at/wp-content/uploads/Flexibilitaets_und_Speicherbedarf_im_AT_Energiesystem_APG_PV-Austria_TU-Graz_d-fine.pdf> | 2026-11-29 | © d-fine GmbH; reuse terms not stated in the document | Household, commercial, and large-scale battery power in MW for 10 regions; total 8,698 MW | PDF p. 31. Local copy: `data/raw/pv_austria/flexibilitaets_und_speicherbedarf.pdf`. SHA-256: `dc2bbe9554e3db666e80b1a7530b46fcb4f08548003961e647112012d2d25718` |
| Austria NUTS-3 boundaries, 2021 | Eurostat GISCO / EuroGeographics | <https://gisco-services.ec.europa.eu/distribution/v2/nuts/geojson/NUTS_RG_10M_2021_4326_LEVL_3.geojson> | 2026-11-29 | © EuroGeographics; GISCO terms | Map geometry, aggregated to the study's 10 regions (Tyrol without East Tyrol; East Tyrol separate) | Local copy: `data/raw/geo/nuts_rg_10m_2021_level3.geojson`. SHA-256: `8220cc08f4635c778bfda18a12406176728ebcd9468f4022a15b9a47cbf24b96` |

Extracted files:

- `data/processed/battery_storage_capacity_2040.xlsx` — sheets
  `Batterieleistung 2040`, `Quelle`, and `2030 vs 2040`.
- `data/processed/battery_storage_capacity_2040.html` — HTML table.
- `data/processed/battery_storage_capacity_2030_map.html` — English interactive
  map for 2030.
- `data/processed/battery_storage_capacity_2040_map.html` — English interactive
  map for 2040. Both maps are generated by
  `scripts/build_battery_storage_map.py` from
  `scripts/battery_map_template.html`.
- `data/processed/battery_storage_austria_2030_2040.html` — single-page site
  with the 2030 and 2040 country maps and a regional change bar chart. Generated
  by `scripts/build_battery_storage_site.py` from
  `scripts/battery_site_template.html`.

Control-total checks:

- 2030: 2,515 MW household + 1,185 MW commercial = 3,700 MW small-scale;
  1,375 MW large-scale; total 5,075 MW.
- 2040: 4,069 MW household + 1,944 MW commercial = 6,013 MW small-scale;
  2,685 MW large-scale; total 8,698 MW.
- Change 2030 → 2040: +3,623 MW (+71.4%).
- The PDF text on pp. 30–31 and the table images supplied by the user agree
  cell-for-cell. The 2040 total matches the executive summary (p. 3).

Caveat: Tables 1 and 2 report **power (MW)**, not energy capacity (MWh). Do not
label them "Kapazität" in the article without making that distinction explicit.

Minimum requirements for each data row:

- Publisher and original URL (not an aggregator or search result).
- Retrieval date and, for files, a SHA-256 checksum.
- Licence or terms that permit reuse.
- The exact table/figure/column used.
- Known caveats or revisions documented by the publisher.

## Context articles

| Article | Publisher | URL | Published | Used for | Accessed |
| ------- | --------- | --- | --------- | -------- | -------- |
| “Wie der Speicherboom gelingt: Mehr Speicher, richtig platziert, richtig getaktet” | KONTEXT Institut | <https://www.kontext-institut.at/presse/speicherboom/> | 2026-10-14 | Current ~1 GW battery power in Austria; 5 GW target; grid tariffs and storage build-out | 2026-11-29 |
| “Wunderwuzzi Batteriespeicher: Bremst Österreich den Boom?” | Der Standard | <https://www.derstandard.at/story/3000000350942/wunderwuzzi-batteriespeicher-bremst-oesterreich-den-boom> | 2026 | Context on the storage boom, grid operators, and tariffs; paywalled beyond the intro | 2026-11-29 |

**Fact-check note:** KONTEXT states that Austria has around **1 GW of battery
power today** and that the target is **5 GW by 2030**, under the Renewable
Expansion Acceleration Act. The draft sentence said “by 2040”; the site uses
the sourced **2030** figure. The study projects **8.7 GW by 2040**. The unit is
battery power (GW/MW), not energy capacity (GWh/MWh).

## Article claims

Draft claims now used in the site:

| Claim | Source | Status |
| ----- | ------ | ------ |
| Storage is the bottleneck for PV expansion; battery storage could help | KONTEXT; Der Standard | Reported / context |
| Austria has around 1 GW of battery power in 2026 | KONTEXT | Verified against source |
| The 2030 target is 5 GW | KONTEXT | Verified against source |
| Battery power rises from 5,075 MW (2030) to 8,698 MW (2040) | APG/PV Austria/TU Graz/d-fine study | Verified against PDF |
| Grid tariffs will make or break the storage build-out | KONTEXT; Der Standard | Reported by sources |

Every number in the final Austria visualisation must point to a source row and
the raw file or response it came from.

## Unresolved inputs

- **Project objectives** were left blank in the brief.
- **Folder mapping** is ambiguous: whether `tests/` is nested under `scripts/`,
  and whether generated dashboards/images belong in `data/` or
  `agent-work/`.
- **Austria visualisation** now includes the battery-power table, English maps
  for 2030 and 2040, the 2030-vs-2040 difference sheet, and the single-page
  site with both maps and the change chart. The standalone HTML table remains
  German. The site has not been deployed; publication target and final
  dimensions remain open.
- **Fact-check skill file** is not installed at its documented path.
- **Manual verification** of the transcribed table by a human is still pending.

## Revision history

| Date | Change |
| ---- | ------ |
| 2026-11-29 | Created. Recorded user constraints, OpenCode documentation, uv installation, and local environment observations. No data sources yet. |
| 2026-11-29 | Added the PV Austria/APG/TU Graz/d-fine study and its Table 2 (battery power by region, 2040); created `battery_storage_capacity_2040.xlsx` and recorded control-total reconciliation. |
| 2026-11-29 | Added the Eurostat NUTS-3 geometry source and built the interactive four-panel map with the Tirol/Osttirol split. |
| 2026-11-29 | Reworked the map: one uniform map, regional totals printed in each region, and a hover/focus breakdown of Haushalt, Gewerbe and Großspeicher. |
| 2026-11-29 | Translated both maps to English, removed the pre-title, added the 2030 map from Table 1, and added the `2030 vs 2040` difference sheet to the workbook. |
| 2026-11-29 | Added the single-page site with both regional tables and an absolute/percent bar chart of 2030→2040 changes. |
| 2026-11-29 | Removed the top summary boxes and replaced the site’s tables with the two country maps; kept the change chart. |
| 2026-11-29 | Added KONTEXT and Der Standard context sources; moved the totals paragraph between the maps, made the storage-bottleneck text the teaser, and inserted the grid-tariff caveat. Corrected the 5 GW target to 2030 per KONTEXT. |
