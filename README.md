# gtfs-trenitalia

[![Updated: Weekly](https://img.shields.io/badge/Updated-Weekly%20(Mondays)-blue)](https://github.com/deryclem/trenitalia-gtfs/actions)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)

Unofficial [GTFS](https://gtfs.org) schedule feed for **Trenitalia**, converted from the NeTEx timetable data Trenitalia publishes through Italy's National Access Point (NAP).

This feed also feeds into [Panto](https://getpanto.app), a real-time train tracking app currently in beta.

**[Download the latest GTFS package (`gtfs-trenitalia.zip`)](./gtfs-trenitalia.zip)**

---

## Services Covered

The feed covers the national rail and bus network published in Trenitalia's NeTEx level 1 feed. Each route's `route_short_name` is `0083_<category>`.

| Category | Service Name | Type | Description |
|---|---|---|---|
| **FR** | Frecciarossa | High-speed rail | High-speed services on dedicated AV corridors |
| **FA** | Frecciargento | High-speed rail | High-speed services connecting main lines and high-speed corridors |
| **FB** | Frecciabianca | Intercity rail | Long-distance services outside high-speed corridors |
| **IC** | Intercity | Intercity rail | Daytime domestic long-distance connections |
| **ICN** | InterCityNotte | Sleeper train | Overnight domestic sleeper services |
| **EC** | Eurocity | International rail | Cross-border daytime services |
| **EN** | Euronight | International sleeper | Cross-border overnight sleeper services |
| **REG** | Regionale | Regional rail | Local and regional stopping services |
| **RV** | Regionale Veloce | Regional rail | Fast regional and semi-direct interurban services |
| **DIR** | Diretto | Regional rail | Regional services with fewer stops than a Regionale |
| **SFM** | Servizio Ferroviario Metropolitano | Commuter rail | Suburban commuter rail networks |
| **MET** | Metropolitano | Urban rail | Urban heavy rail services |
| **EXP** | Espresso | Tourist rail | Special tourist services |
| **BUS** | Autobus | Bus | Connecting bus routes and rail replacement services |

---

## Where the data comes from

| Source | What it provides |
|---|---|
| [Italy's NAP](https://www.cciss.it/nap/mmtis/public/en/catalog/Dataset/1077621) | Trenitalia's NeTEx level 1 feed (Italian/EPIP profile): stops, lines, calendars, timetabled passing times, and track geometry (`ServiceLink`). |
| [MMTIS/badger](https://github.com/MMTIS/badger) | NeTEx to GTFS conversion engine, used as a submodule in `vendor/badger`. The submodule currently points to a [fork](https://github.com/deryclem/badger) that fixes how `ValidDayBits` holes are converted (see Calendars below). |
| `generate.py` | Pipeline orchestration: download, metadata extraction, conversion, post-processing and sanity checks. |
| `scripts/generate_shapes.py` | Builds `shapes.txt` from `ServiceLink` geometry, since badger does not write it. |

The download uses the NAP's `checkedResource` asset rather than `resource`. `resource` is the latest publish, but its service dates start about two weeks after its publish date, which leaves a gap for near-term dates on a weekly run. `checkedResource` is about two weeks older, but its coverage starts before its publish date.

---

## What the feed adds to the badger output

- **Calendars**: NeTEx `ValidDayBits` give the real running days. Days marked as not running inside a period are written to `calendar_dates.txt` as `exception_type=2`.
- **Boarding and alighting restrictions**: `pickup_type` and `drop_off_type` in `stop_times.txt` come from `StopPointInJourneyPattern` (`<ForBoarding>false` gives `pickup_type=1`, `<ForAlighting>false` gives `drop_off_type=1`).
- **Station codes**: `stop_code` is set on every parent station in `stops.txt` from `<StopPlace><PrivateCode>` (UIC station code). The run fails if a parent station has none.
- **Train numbers**: `trip_short_name` is the NeTEx `ServiceJourney/Name`.
- **Shapes**: `shapes.txt` is built from `ServiceLink` coordinates, with identical geometries shared between trips.
- **Feed metadata**: `feed_info.txt` (publisher, validity dates, NeTEx publication timestamp) and `attributions.txt` are generated.
- **Agency**: `agency_timezone` is forced to `Europe/Rome` (badger defaults to `Europe/Amsterdam`) and `agency_lang` to `it`.
- **Station names**: four names whose trailing accented letter is corrupted to `�` in the source ("Annà", "Palermo Libertà", "Cirié", "Macerata Università") are restored from a fixed list in `generate.py`. Other corrupted names are not touched.
- **Levels**: the non-standard `name` column in `levels.txt` is renamed to `level_name`.

---

## Generating

Requires `git`, Python 3.12 and [uv](https://github.com/astral-sh/uv). Network access to the NAP is needed. Badger's own dependencies are installed by `uv sync`.

```bash
git submodule update --init --recursive
cd vendor/badger && uv venv --python 3.12 && uv sync && sh scripts/generate-schema.sh && cd ../..
uv run --python 3.12 --with-requirements requirements.txt python3 generate.py
```

The [GitHub Actions workflow](.github/workflows/generate.yml) runs this every Monday at 04:00 UTC, and can be started by hand from the Actions tab. It commits `gtfs-trenitalia.zip` and `.last_publication_timestamp` when they change.

Behaviors worth knowing:

- The download is retried up to 6 times with an increasing delay, and the gzip is read to the end to catch truncated files. The server sends no `Content-Length` and ignores `Range`, so a failed download restarts from zero.
- If the downloaded file does not contain Trenitalia's operator id, the run stops and the existing feed is kept.
- If the `PublicationTimestamp` is the same as at the previous run, a warning is printed and the feed is regenerated anyway.
- The checks before writing the final state cover required files, orphan `stop_id` and `shape_id`, missing parent `stop_code`, and empty stops or stop times.
- The `work/` directory is deleted at the end of a successful run.

---

## Known Limitations

- **No trip headsigns**: Trenitalia's NeTEx has no `DestinationDisplay` elements, so `trip_headsign` is empty.
- **Source freshness**: because of `checkedResource`, the feed can lag the newest NAP publication by about two weeks.
- **Corrections depend on the source**: the station name fixes and the `ValidDayBits` handling only compensate for the current NeTEx and badger. If the source is fixed, they do nothing.

---

## License & Attribution

This GTFS dataset and generator code are licensed under the **[Creative Commons Attribution 4.0 International License (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)** © 2026 Clément Desouche ([@deryclem](https://github.com/deryclem)).

Adapted from raw NeTEx data published by Trenitalia S.p.A. via Italy's National Access Point (CCISS / Ministry of Infrastructure and Transport) under Italian CAD art. 52 and EU Regulation 2017/1926. Not affiliated with Trenitalia S.p.A.
