# Deposit for the CMS-4214-P public comment, December 2026

The reports behind every figure in a public comment on CMS proposed rule CMS-4214-P (docket CMS-2026-3533), and the one script that prints those figures from them.

## Reproduce the figures

```
node scripts/figures/figure_sheet.mjs
```

Node 22, nothing else: no database, no network, no packages. The script reads only the report files in `supabase/reference/`. Its output is in `docs/expected_output.md`, and its SHA-256 is:

```
7b13e5465546f063ad19ac82bb328949b7a18ff2b2d2e7b30b5971bc3d42093f
```

The checksum was produced on Linux from both a fresh clone and the release zip, with networking switched off. `.gitattributes` turns off line-ending conversion, so a clone on Windows gives the same bytes.

## What is here

| Path | What it is |
|---|---|
| `scripts/figures/figure_sheet.mjs` | Prints every cited figure from the reports |
| `scripts/lib/stats.mjs`, `scripts/lib/e2sfca.mjs` | The Spearman confidence interval (Fisher z, Bonett and Wright 2000) the script uses, and the rank function it depends on. `e2sfca.mjs` also holds the access calculation: Enhanced Two-Step Floating Catchment Area (Luo & Qi 2009) with a continuous Gaussian distance decay (Dai 2010) and car and no-car travel groups (Mao & Nekorchuk 2013) |
| `supabase/reference/access-e2sfca/` | One drive-time access report per state, the District of Columbia and Puerto Rico (52), and five public transit pilot reports (Boston, Chicago, New York City, Philadelphia, Washington DC) |
| `supabase/reference/access-national.md` | Drive-time access against the 10-mile count over all 33,295 ZIP code areas |
| `supabase/reference/address-check.md` | NPPES practice addresses compared with CMS Doctors and Clinicians, run 2026-12-04 |
| `supabase/reference/moved-billing.md` | Clinicians shown at a Medicare address, looked up in the 2024 Medicare by-provider file |
| `supabase/reference/backtest-entry.md`, `backtest-entry-stats.json` | The county outcome back-test (preventable hospital stays, ER visits, readmissions) against the HRSA shortage designation |
| `docs/expected_output.md` | What the command prints |

The reports were written by read-only jobs against the database on the dates each one states. The jobs, the database and the rest of the platform are not part of this deposit.

## Data sources and as-of dates

| Source | Version | As of |
|---|---|---|
| NPPES (CMS) | November 2026 monthly file plus weekly files | through 2026-11-15 for the drive-time reports; through 2026-11-22 plus part of 11/23 to 11/29 for the 2026-12-04 address check |
| CMS Doctors and Clinicians (`mj5m-pzi6`) | release 2026-10-30 | |
| Medicare Physician & Other Practitioners, by Provider | data year 2024 | |
| CDC PLACES, ZCTA (`qnzd-25i4`), 2025 release | measures for 2023 (most) and 2022 (five) | |
| Census ACS 5-year | 2020 to 2024, by ZCTA | |
| Census TIGER/Line 2020 TABBLOCK20 and the 2020 ZCTA-to-block file | 2020 | population-weighted ZIP centres |
| OpenStreetMap, Geofabrik state extracts | 2026-11-18T21:21:02Z | routed with OSRM v5.27.1 (MLD, stock car and foot profiles) |
| NUCC Health Care Provider Taxonomy | 26.1 | |
| County Health Rankings, measure v005 | 2025 release | |
| CMS 2026 HSD Reference File | contract year 2026, updated 2025-12-17 | |
| HUD USPS ZIP-county crosswalk | quarterly | each ZIP's main county |

Drive times in the reports are derived from OpenStreetMap data, © OpenStreetMap contributors, available under the Open Database License (ODbL).

## Versions

- **v1.1** (this version): the reports and the figure script only. Same figures and same checksum as v1.0.
- **v1.0**: also carried the analysis pipeline, the platform's scoring model and specialty code tables, and working notes. Superseded by v1.1. Its figure-sheet notes give a wrong reason for the 184 ZIP code areas left out of the CMS time-limit check: they have no ZIP-to-county assignment in the data used, not a failed match to the HSD county file.

## Licence

Code (`scripts/`) is under the MIT License; reports, documents and tables (`docs/`, `supabase/reference/`, this README) are under CC BY 4.0. See `LICENSE` and `LICENSE-CC-BY-4.0`. Third-party data keep their own terms.
