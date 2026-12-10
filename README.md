# teal_neue

**Exploratory, Safety, Efficacy, and 135 TLG Catalog outputs unified in one fast, modern [`teal`](https://insightsengineering.github.io/teal/) app.**

Instead of juggling three separate `teal.gallery` apps with mismatched filters and dated styling, **`teal.neue`** combines all three clinical workflows on a single validated, cached CDISC ADaM pipeline—layered with the zero-Sass **Instrument** look, keyboard-first navigation, plot comparison tools, and an ink-blue dark mode. Still recognisably `teal`, just built for people who read clinical data all day.

*(The R package name is `teal.neue`, since R package names cannot contain underscores.)*

![Study at a glance home page](docs/features/01-home.jpg)

---

## Why teal_neue

- **Three Clinical Apps in One** — Exploratory, Safety (`SAFFL == "Y"`), and Efficacy (`ITTFL == "Y"`) modules plus shared Data Table and Variable Browser, each with correct module-specific starting populations.
- **Complete 135-Output TLG Catalog** — 87 tables, 29 listings, and 19 graphs across 16 searchable topic pages computed live on filtered data, each with reproducible **Show R code** and per-filter caching.
- **Validated, Fast ADaM Pipeline** — Ingests bundled CDISC data, freshly generated synthetic cohorts, or your own Parquet study folders; validates data contracts upfront; caches to memory & disk for instant relaunches; maps placeholder AE codes to readable MedDRA-style terms.
- **Workflow Tools That Save Hours** — Interactive *Study at a glance* home widgets; `Ctrl/Cmd+K` Command Bar reaching every module and all 135 TLGs; shareable deep links; hover plot tools to zoom, pan, **pin and swipe-compare** plots after changing filters; one-click table copy to Excel/CSV.
- **Modern Instrument UI, Zero Sass Overhead** — Crisp dot-grid canvas, Inter & JetBrains Mono typography, category tints, customizable Appearance panel, and an ink-blue dark mode that keeps plots as crisp white paper with zero network requests.

---

## Architecture

![How teal_neue works](docs/images/architecture.svg)

---

## Feature Highlights

### Unified Analysis Modules & 135-Output TLG Catalog

Move seamlessly from exploratory checks to regulatory safety/efficacy modules and all 135 [TLG Catalog](https://insightsengineering.github.io/tlg-catalog/stable/tlg-index.html) outputs without losing filter state or reproducibility.

| Clinical Analysis Module | 135-Output TLG Catalog |
|---|---|
| ![Analysis module](docs/features/03-analysis-module.jpg) | ![TLG Catalog](docs/features/07-tlg-catalog.jpg) |

### Keyboard-First Navigation, Appearance & Dark Mode

Jump anywhere with `Ctrl/Cmd+K`, tune density and contrast in the Appearance panel, and toggle dark mode with a circular reveal and zero white flash on load.

| Command Bar (`Ctrl/Cmd+K`) | Appearance Panel |
|---|---|
| ![Command bar](docs/features/04-command-bar.jpg) | ![Appearance](docs/features/06-appearance.jpg) |

![Study at a glance in dark mode](docs/features/02-home-dark.jpg)

---

## Delivery Formats

| Format | Status | Entry Point |
|---|---|---|
| **Shiny** | Ready | `run_app()`, `teal_neue_app()`, `app.R` |
| **Quarto** | Planned | `teal_neue_export_quarto(outputs, data)` |
| **HTML** | Planned | `teal_neue_export_html(data)` |

---

## Quick Start

```r
# Install pinned dependencies and package
renv::restore()
devtools::install()
# Optional: for Parquet ADaM folders
install.packages("arrow")
```

```r
library(teal.neue)

run_app()                                                          # bundled synthetic CDISC data
run_app(source = "synthetic", synthetic = list(N = 200, seed = 7)) # fresh synthetic cohort
run_app(source = "parquet", parquet_dir = "path/to/adam")          # adsl.parquet, adae.parquet, ...
```

Or open `app.R` in RStudio and click **Run App**. After closing, `ADSL`, `ADAE`, and derived datasets remain in your Global Environment (or load directly via `neue <- load_teal_neue_data(cache_global = TRUE)`).

---

## Documentation

- **[Reference Guide](docs/REFERENCE.md)** — Keyboard shortcuts, R options, TLG Catalog details, data pipeline, file map, and development/testing commands
- **Package Vignettes** — `vignette("teal_neue")`, `vignette("data-sources")`, `vignette("development")`

---

## License

MIT © teal_neue authors. Bundled fonts: Inter & JetBrains Mono (SIL OFL 1.1, `inst/www/fonts/OFL.txt`). Built on [`teal`](https://insightsengineering.github.io/teal/) and the `teal.gallery` templates (`inst/templates/`).
