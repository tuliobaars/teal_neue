# teal_neue Reference Guide

Detailed reference for keyboard shortcuts, R options, TLG Catalog coverage, the ADaM data pipeline, package layout, and development commands.

---

## Keyboard Shortcuts

| Keys | Action |
|---|---|
| `Ctrl K` / `Cmd K`, `/` | Open Command Bar (jump to any module, TLG output, or action) |
| `H` | Go to Home (*Study at a glance*) |
| `[` `]` | Previous / next module |
| `T` `A` `D` | Toggle light/dark mode, open Appearance panel, cycle spacing density |
| `F` `\` | Toggle focus mode, toggle filter panel |
| `C` `P` `L` | Show R code, view pinned plots, copy deep link to current view |
| `?` | Show all shortcuts |

---

## Look, Feel & R Options

```r
options(teal_neue.color_mode = "dark")  # "light" (default), "dark", or "auto" (follows OS)
options(teal_neue.motion = FALSE)       # disable animations
options(teal_neue.app_cache = FALSE)    # rebuild app object on every run_app()
options(teal_neue.ggtheme = "bw")       # default ggplot2 theme for exploratory plots ("minimal")
options(teal_neue.style = FALSE)        # revert to plain teal styling
```

See `?teal_neue_options` for the complete list. Plot themes flow through `teal.ggplot2_args` (`R/plot_theme.R`) so they appear in every module's **Show R code** without hardcoding font families that could break PDF export on other machines.

---

## TLG Catalog (135 Outputs)

The **TLG Catalog** tab reproduces 87 tables, 29 listings, and 19 graphs across 16 topic pages (*Adverse Events*, *Concomitant Medications*, *Deaths*, *Demography*, *Disclosures*, *Disposition*, *ECG*, *Efficacy*, *Exposure*, *Lab Results*, *Medical History*, *Pharmacokinetics*, *Anti-Drug Antibodies*, *Risk Management Plan*, *Vital Signs*, *Other Graphs*).

- Follows the official [TLG Catalog](https://insightsengineering.github.io/tlg-catalog/stable/tlg-index.html) (`tern`, `rtables`, `rlistings`, `tern.mmrm`) adapted to the app's filtered datasets, with direct links to catalog docs.
- Outputs requiring specialized datasets not loaded by default (`ADPC`, `ADPP`, `ADAB`, `ADMH`, `ADHY`) automatically use `random.cdisc.data` examples restricted to filtered subjects (`tlg_example_data()`) and label this clearly.
- `RBMIT01` requires the optional `rbmi` package and displays a clear note if absent.
- Output failures are isolated per output (displaying the error + R code without breaking other pages), and results are cached until filters change.

---

## Data Pipeline

```
 source ──► ingest_adam() ──► validate_adam() ──► preprocess_adam() ──► cache ──► app
```

| Step | Function | Details |
|---|---|---|
| **Ingestion** | `ingest_adam()` | `"bundled"`, `"synthetic"` (`N`, `seed`), or `"parquet"` (`parquet_dir`) |
| **Contract** | `validate_adam()`, `check_app_defaults()` | Validates required datasets, columns, and pre-selected module defaults before launch |
| **Pre-processing** | `preprocess_adam()` | Applies `teal.gallery` derivations and readable MedDRA-style AE terms |
| **Caching** | `load_teal_neue_data()` | Memory → disk → fresh build with automatic invalidation (`teal_neue_clear_cache()`) |
| **`teal` Data** | `build_teal_neue_data()` | Attaches reproducible R code and CDISC join keys |

---

## Package File Map

| Feature | Files |
|---|---|
| Theme, typography & dark mode | `inst/www/teal_neue.css` (zero-Sass Bootstrap CSS variables over `teal`) |
| Command bar, deep links, shortcuts, plot compare & hover tools | `inst/www/teal_neue.js` |
| Header, footer, favicon & command-bar index | `R/app_ui.R` (`teal_neue_index()`) |
| Home page (*Study at a glance*) | `R/overview.R`, `inst/www/teal_neue.js` |
| 135 TLG Catalog outputs | `R/tlg_catalog.R`, `R/tlg_entries_*.R`, `inst/www/tlg_catalog.*` |
| Reproducible plot defaults | `R/plot_theme.R` (`teal_neue_ggplot2_args()`) |

---

## Development & Testing

```r
devtools::load_all()
devtools::document()   # regenerate man/ and NAMESPACE
devtools::test()       # runs data invariants across bundled, synthetic & parquet round-trips
devtools::check()

# Fast test loop on bundled data only:
Sys.setenv(TEAL_NEUE_TEST_SCENARIOS = "bundled")
```
