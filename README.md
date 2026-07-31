# Sensitivity-screened inference routing: reproduction bundle

This repository contains the code, processed inputs, source tables and rendered figures used for the manuscript **Sensitivity-screened inference routing reduces grid delivery pressure on AI adoption in Europe**.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python run_all.py
```

The pipeline checks required inputs, rebuilds numerical outputs and renders the script-rendered figures. Outputs are written to `paper_figures/`, `tables/`, `results/` and `support_data/`.

## Repository structure

| Path | Purpose |
|---|---|
| `code/` | Analysis modules for demand conversion, waiting-time envelopes, migration scans, scenario calculations and table export. |
| `figure_code/` | Figure-rendering scripts for the main text and Supplementary Information. |
| `data/source_tables/` | Processed country-level input tables used directly by the analysis. |
| `data/cache/` | Cached public time-series inputs used for temporal-opportunity diagnostics. |
| `source_data/` | Small redistributed source tables and public planning extracts used to build processed inputs. |
| `support_data/` | Figure source data, dense scan surfaces and intermediate diagnostics supporting the manuscript and SI. |
| `tables/` | Main-text and supplementary table source files in CSV and LaTeX formats. |
| `paper_figures/` | Rendered manuscript and supplementary figures in PNG and SVG formats. |
| `model/` | Notes on the PyPSA-Eur interface and reduced response-table workflow. |
| `main_manuscript.tex` | Main manuscript LaTeX source. |
| `supplementary_information.tex` | Supplementary Information LaTeX source. |

## Pipeline order and figure mapping

| Stage | Command or module | Main outputs |
|---|---|---|
| Input check | `python code/verify_inputs.py` | Confirms required processed input tables. |
| Core analysis | `python code/run_full_analysis.py` | Main tables, supplementary tables, support data and dense migration-scan outputs. |
| Main figures | `python figure_code/render_main_figures.py` | Figures 1-7 in `paper_figures/`. |
| Supplementary figures | `python figure_code/render_all_figures.py` | Supplementary figures in `paper_figures/`. |
| Full reproduction | `python run_all.py` | Runs the input check, analysis and figure rendering sequence. |

## Inputs

The repository includes processed inputs required for the published analysis. The principal external sources are Eurostat enterprise AI adoption and gross-value-added tables, European Commission planning documents, ENTSO-E TYNDP 2024, IEA Energy and AI, U.S. EIA hourly load data, the open China hourly load record and PyPSA-Eur. The access routes are listed in `EXTERNAL_DATA.md` and in the manuscript Data availability statement.

Large solved PyPSA-Eur network files are not committed. The repository includes reduced country-level PyPSA-Eur response tables and waiting-time diagnostics. To substitute a new power-system solve, place the processed component-requirement table in `data/source_tables/` and rerun the analysis pipeline.

## Reproducibility notes

- Python 3.10 or newer is recommended.
- The map figures require `geopandas` and `shapely`.
- `support_data/migration_full_scan_source.csv.gz` contains the dense scan surface used for the API-cost and migration-share analysis.
- Running the full pipeline overwrites generated files in `paper_figures/`, `tables/`, `results/` and `support_data/`.

## Data archive

The processed data archive associated with the manuscript will be deposited on Zenodo at https://zenodo.org/uploads/21508369. After publication of the Zenodo record, replace the draft upload URL with the assigned DOI in citations and metadata.

## Citation

Please cite the associated manuscript and the archived Zenodo data record. A machine-readable citation file is provided in `CITATION.cff`.

## Licence

Code is released under the MIT Licence. Processed data and figure/table source data are released under CC BY 4.0 unless otherwise noted. Reused third-party data remain subject to their original licences and terms of use.

## Contact

Correspondence: Qi Wang (wangqi@seu.edu.cn) and Wei He (wei.4.he@kcl.ac.uk).

