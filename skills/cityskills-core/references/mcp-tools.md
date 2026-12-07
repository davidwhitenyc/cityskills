# The two servers and their tools

Read this before the first server call in a task. It is the only cityskills file that names server tools. The rules in `../SKILL.md` ("Rules for the servers") apply to every call described here.

Checked against ny-data-registry-mcp 0.4.0 and socrata-mcp-server 0.9.2.

## Which server for what

| You want to… | Use |
|---|---|
| Find which portals or agencies publish data about a place or topic | Registry: `find_sources`, `list_sources_for_place` |
| Find datasets by topic, keyword, place, format or date | Registry: `search_datasets` |
| See a dataset's columns, formats, licence or publisher | Registry: `get_dataset_columns` |
| Find datasets that share a join key (BBL, district, tract…) | Registry: `find_joinable` |
| Learn how to get data from a source, and which server handles it | Registry: `how_to_query` |
| Check that a dataset still exists and how fresh it is | Socrata: `get_data` with `type: "metadata"` or `"metrics"` |
| Read rows, count, filter or group a Socrata dataset | Socrata: `get_data` with `type: "query"` |
| Say where data comes from and whether it is official | Registry: `about_data` |

The registry describes datasets; it does not hold the data. Socrata reads the data itself. Find with the registry, then read with Socrata.

## What counts as a search term

Rule 1 in `../SKILL.md` limits what is sent to the servers to the notes file's "Search terms". In practice:

- **Must come from "Search terms":** free text you send to a server. That is `query` in `find_sources` and `search_datasets`, `query` and `q` in `get_data`, and any text values written into a SoQL `where` clause.
- **Public identifiers, not search terms:** portal domains, dataset IDs, source IDs, topic names from the fixed list, NYC place names (boroughs, districts), dates, column names and SoQL keywords. Use these as needed.

## The registry: ny-data-registry-mcp

**Every answer carries `data_source`**: the source, its publisher, a link, how current it is, and a `cite` line to quote. Answers drawing on several sources list each in `data_sources`. When citing (rule 8), quote `cite`. The server's own instructions ask agents to use `about_data` for questions about where data comes from, and never to call data official when it says "BetaNYC modified this data" or "BetaNYC produced this"; name the official record it gives instead.

**The dataset index is a snapshot**, downloaded on first start and refreshed from BetaNYC's nightly build. Results can differ slightly between users. Confirm freshness live with Socrata before relying on it (rule 7).

### `find_sources`
Finds portals and sources (state, county, city, agency, library, nonprofit) by topic, name or place. Searches portal names and notes, not dataset titles.
- `query` (required): free text (a search term).
- `place`: county, city, NYC borough or region.
- `tier`: 1 statewide, 2 state agencies, 3 local government, 4 nonprofit or academic.
- `platform_family`: `socrata`, `arcgis-hub`, `arcgis-enterprise`, `arcgis-server`, `ckan`, `geoblacklight`, `custom-api`, `none`.
- `has_api`, `key_required` (`Y`, `N`, `UNCONFIRMED`, `—`), `status` (default `live`; `any` includes `no-portal`, `dead`, `UNCONFIRMED`), `limit` (default 10, max 50).
- Returns each source's portal URL, platform family, API type, dataset count, status and last-verified date.

### `list_sources_for_place`
Everything the registry knows for one place: its own portals, sources for places inside it, regional and statewide sources.
- `place` (required): e.g. `NYC`, `Queens`. `include_statewide` (default true), `limit` (default 25, max 100).
- Says plainly whether the place has a portal, was checked and has none (`no-portal-exists`), or is not in the registry (`not-in-registry`, which means **unchecked, not absent**). Keep that distinction when reporting.

### `search_datasets`
Searches dataset titles, descriptions, tags and column names across the harvested Socrata and ArcGIS portals.
- `query`: free text (a search term). Optional when `topic` is given.
- `topic`: one of 24 shared topics: `environment`, `government`, `transportation`, `landuse`, `water`, `education`, `boundaries`, `finance`, `recreation`, `health`, `economy`, `utilities`, `safety`, `buildings`, `basemaps`, `demographics`, `social`, `housing`, `property`, `quality_of_life`, `climate`, `elections`, `agriculture`, `sanitation`. A topic alone lists that topic, most-viewed first.
- `place`, `portal`, `platform_family`, `format` (csv, json, geojson, shapefile, kml, api, arcgis, xlsx, geopackage, pdf), `updated_since` (YYYY-MM-DD).
- `detail`: `compact` (default) or `full`. **Use `full` when you plan to read the data**: only full rows carry `query_with: { mcp: "socrata", domain, dataset_id }`, the domain and 4x4 the Socrata server needs. Compact rows give the registry's `dataset_id`, name, portal, type, updated date, URL and formats.
- `group_by` (`portal`, `entity`, `county`, `platform_family`) with `top_per_group` (default 3): counts per group instead of a list.
- `limit` (default 10, max 50), `offset` (rarely needed; turns off the summary and CSV), `export` (`auto` default, `always`, `never`).
- Returns `total_matches` (the true count). When matches don't fit, it also counts them by portal and writes every match to a CSV on the user's computer (`export.path`). It lists the registry portals the index does not search, so **an empty result is not proof that data doesn't exist**.

### `get_dataset_columns`
- `dataset` (required): the registry's `dataset_id`, a Socrata 4x4, an ArcGIS item ID or the dataset URL.
- `standard`: `croissant` or `dcat-us` returns the description in that standard instead.
- `limit` (default 100, max 500), `offset`.
- Returns column names, types and descriptions, every distribution (format and URL), licence, publisher, extent and per-field provenance. **A licence is never inferred**: where the portal gives none, it may link a terms page, labelled "terms page, not a license". Report it that way.

### `find_joinable`
- `dataset` (required), `column` (one key, e.g. `BBL`), `limit_per_key` (default 10, max 50).
- Returns datasets that share a join key with this one, grouped by key: BBL, BIN, borough, community district, council district, census tract, SWIS, FIPS, ZIP. Uses a curated key map, not column-name matching.

### `how_to_query`
- One of `source_id`, `registry_id` or `entity` (required). `limit`, `offset` when several rows match.
- Returns the source, its API type, whether a key is needed and which variable holds it, an example request, and which server to use. Endpoints are copied from the registry, never guessed.
- **Warnings to pass on:** `UNCONFIRMED`; `DEAD` (do not query it); `NO PORTAL` (the notes say what it does publish); `UNDOCUMENTED` (found by inspection; the server never calls it); `GATED` (access by account or request; not queryable).
- **Handoffs:** for a live Socrata source it names the `socrata` server and its domain. For ArcGIS it says no MCP server queries ArcGIS services yet. For some sources it names another BetaNYC server (NYC311, NYC Council, NYS Senate, NYC Comptroller, NYC City Record, MTA), which cityskills does not include: tell the user it's a separate install (rule 6).

### `check_source`
- One of `source_id`, `registry_id` or `url`.
- Makes exactly one live request to the portal and reports HTTP status, response time, redirects and whether that matches the registry. Never calls key-required or gated sources.

### `whats_new`
- `since` (required, YYYY-MM-DD), `portal`, `limit` (default 50, max 200).
- Datasets added, changed or removed in the index since a date.

### `whats_changed`
- `since`, `tag` (`Site`, `Data`, `MCP`, `Correction`), `limit` (default 10, max 50).
- Changes to the server and its data, including corrections. **Call it before reusing a figure from an earlier session** (rule 7).

### `list_topics`, `registry_info`, `about_data`, `about_betanyc`
- `list_topics` (`portal` optional): the 24 topics with dataset counts.
- `registry_info`: registry counts, and the index's size, age and update status.
- `about_data` (`topic` optional: a source ID or tool name): where the data comes from, whether it is official, what it covers and how to cite it.
- `about_betanyc`: who built the server and where to report a problem with it.

## Socrata: socrata-mcp-server

Reads metadata and data from Socrata portals such as NYC Open Data (`data.cityofnewyork.us`) and data.ny.gov (`data.ny.gov`).

**cityskills configures no default portal.** The server's own README shows NYC Open Data as a default; cityskills leaves it unset so that a call to the wrong portal fails loudly instead of silently searching NYC. So every `get_data` call passes `domain` (rule 2). The server also accepts `portal` as another name for `domain`; use `domain`.

### `get_data`
- `type` (required):
  - `catalog`: search one portal's datasets. Give `domain` and a `query` (a search term).
  - `metadata`: one dataset's details. Give `domain` and `dataset_id` (the 4x4).
  - `query`: read rows. Give `domain`, `dataset_id`, and SoQL parts (`select`, `where`, `order`, `group`, `having`), or a full SoQL statement in `query`. `q` is full-text search within the dataset (a search term).
  - `metrics`: dataset metrics, including the row count. The row count is always fetched anonymously.
- `limit`: a string, e.g. `"100"` or `"all"`. For `query`, at most 10,000 rows per call; `"all"` returns up to 10,000, with `next_offset` when more remain. Page with `offset`.
- Prefer aggregates (`select count(*)`, `group`) over pulling rows, especially for data that names individuals (rule 5).

### `fetch`
- `id` (required): `dataset:<portal-host>:<dataset-id>`, `record:<portal-host>:<dataset-id>:<row-id>`, or the dataset's URL. The portal must be named.

### `search`
Not available in cityskills: it only searches a default portal, and none is set, so the server refuses it. Use `get_data` with `type: "catalog"` and a `domain`, or the registry's `search_datasets`.

## Common sequences

1. **Find and read a dataset:** `search_datasets` with `detail: "full"` → take `query_with.domain` and `query_with.dataset_id` → `get_data` `type: "metadata"` to confirm it is current → `get_data` `type: "query"`.
2. **What exists for a place:** `list_sources_for_place` with `place: "NYC"` (or a borough) → `search_datasets` with `place` and a `topic`.
3. **How to reach a source:** `find_sources` → `how_to_query` with its `source_id` → follow the handoff, or report it per rule 6.
4. **Check before relying:** `get_data` `type: "metadata"` or `"metrics"` for last-updated and row count; `whats_changed` before reusing an earlier figure.
5. **Join datasets:** `find_joinable` on one dataset → confirm each candidate with `get_dataset_columns`.
6. **Where data comes from:** `about_data` with the source or tool → quote its `cite` line and its answer on whether the data is official.
