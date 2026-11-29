# Inference routing and grid delivery pressure: reproduction bundle

This repository contains analysis code, processed inputs, model context and numerical results for **Sensitivity-screened inference routing reduces grid delivery pressure on AI adoption in Europe**. It supports the calculation of country-level grid-delivery pressure, sensitivity-screened inference routing, receiving-resource allocations, and service cost and emissions accounts.

Code and small inputs are distributed here; the accompanying data and model archives are hosted on [Zenodo](https://doi.org/10.5281/zenodo.24644662). Download both sets to assemble the complete numerical reproduction package.

## Files on GitHub and Zenodo

| Location | File | Contents |
|---|---|---|
| GitHub | `code.zip` | Analysis scripts, run entries, environment, numerical register, results, table exports, metadata, verification records and source terms |
| GitHub | `data.zip` | Small processed inputs and three supplementary figure-source CSVs |
| GitHub | `restore.zip` | Unpacker and archive/checksum index |
| [Zenodo](https://doi.org/10.5281/zenodo.24644662) | `source_data.zip` | Figure source arrays, source records and scenario indices |
| [Zenodo](https://doi.org/10.5281/zenodo.24644662) | `support_data.zip` | Supporting observations, compressed raw traces and diagnostics |
| [Zenodo](https://doi.org/10.5281/zenodo.24644662) | `model.zip` | Reference model, response bank and separately documented operating-network context |

GitHub also supplies this README, `EXTERNAL_DATA.md`, `CITATION.cff`, `LICENSE`, `LICENSE-DATA.txt` and `requirements.txt`. All archives are ordinary ZIPs; there are no numbered parts.

### Zenodo data record

Download the three data archives from **[Zenodo, DOI: 10.5281/zenodo.24644662](https://doi.org/10.5281/zenodo.24644662)**. The [all-versions DOI](https://doi.org/10.5281/zenodo.21508368) links the record's version history. The index inside `restore.zip` records the exact matching hashes for these files.

Three additional figure-source CSVs (`R4_Local_Retention_Normalized.csv`, `R4_Local_Retention_Source.csv` and `R4_Site_Splitting_Source.csv`) are carried in GitHub's `data.zip` and restored into `source_data/response_figures/`. They supplement the Zenodo source-data archive without duplicating files.

## Quick start

### Download and restore

1. Download this GitHub repository (Code → Download ZIP, then extract it), or clone it.
2. Download **`source_data.zip`, `support_data.zip` and `model.zip` from the Zenodo record above**. Place them beside GitHub's `code.zip`, `data.zip` and `restore.zip`.
3. Extract `restore.zip` in that directory, retaining its `restore/` subdirectory.
4. With Python 3.12, run:

```text
python restore/unpack_package.py --output reproduction
cd reproduction
python validate_package.py
```

The standard-library unpacker verifies all five scientific archives and the 650 restored files, and refuses to overwrite a non-empty output directory. Each archive can also be opened with a normal ZIP tool; all five must be extracted into the same directory for reproduction. GitHub alone is not the complete input dataset.

### Install dependencies and run

From the restored `reproduction/` directory, create a virtual environment:

```text
python -m venv .venv
```

Activate it using the command for your terminal:

| Terminal | Activation command |
|---|---|
| Windows Command Prompt | `.venv\Scripts\activate.bat` |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| macOS/Linux shell | `source .venv/bin/activate` |

Then install the pinned dependencies and run the analysis:

```text
python -m pip install -r requirements.txt
python run_all.py --country-controls --raw-trace
```

The full command processes the supplied observations, reconstructs the Azure code trace, evaluates routing and resource accounts, and runs numerical checks and country controls. Optimisation uses SciPy/HiGHS and requires no commercial solver.

Raw-trace reconstruction requires approximately 700 MB of additional disk space. Omit `--raw-trace` to use the supplied trace summaries; omit `--country-controls` to skip the additional country-control calculations. Logs are written to `results/logs/`, and `results/run_receipt.json` records each stage's exit status and elapsed time.

## Restored package structure

The following paths refer to the assembled `reproduction/` directory, after extracting the GitHub and Zenodo archives together.

| Path | Purpose |
|---|---|
| `code/` | Observation processing, service-demand calculations, routing, resource accounts, sensitivity controls and numerical checks |
| `data/` | Processed inputs and numerical scan data used by the analysis |
| `source_data/` | Figure-source arrays, source records, scenario indices and supplementary control data |
| `support_data/` | Supporting observations, compressed raw traces, sensitivity results and diagnostics |
| `model/reference/` | Reference implementation, country response bank, parameter tables and source registry |
| `model/operating_context/` | Separately documented input workbook and operating-network assets |
| `results/` | Numerical allocations, service accounts, checks and run logs |
| `tables/` | Main-text and supplementary table exports in CSV and LaTeX formats |
| `metadata/` | Response-bank identity, model-asset metadata and provenance documentation |
| `validation/` | Supplied verification records and numerical consistency checks |
| `licenses/` | Terms and attribution for redistributed third-party material |
| `DATA_DICTIONARY.md` | Descriptions of data fields and units |
| `NUMERICAL_REGISTER.csv` | Full-precision reported values linked to their source rows |
| `FILE_MANIFEST.csv` | File inventory, sizes and SHA-256 hashes for the distributed package |
| `RELEASE.json` | Package identity and data-archive information |

Numerical figure-source data are included. Rendered publication figures, the standalone figure-rendering pipeline and manuscript/SI/response documents are distributed separately from this package.

## Workflow and verification

Run these commands from the restored package root, with the virtual environment activated.

| Stage | Command | Purpose |
|---|---|---|
| Distributed-file integrity | `python validate_package.py` | Checks the supplied file inventory and hashes; run before regenerating outputs |
| Core numerical analysis | `python run_all.py` | Processes supplied inputs and executes the routing, service-account, sensitivity and numerical-check sequence |
| Analysis with additional controls | `python run_all.py --country-controls --raw-trace` | Adds raw-trace reconstruction and processing, plus country-control calculations |
| Numerical check workflow | `python run_checks.py` | Runs selected analysis and consistency-check modules; saves records under `results/numerical_checks/` |
| Figure-source consistency | `python code/check_figure_consistency.py` | Checks numerical relationships in the supplied figure-source data |
| Model metadata inspection | `python code/inspect_response_metadata.py` | Inspects the supplied response-bank and model metadata |

`run_all.py` executes its stages in dependency order: enterprise indicators and pressure/energy controls; workload evidence and service/eligibility controls; routing and prior-hosting accounts; resource and sensitivity surfaces; response validation, numerical checks and reference weights. With `--raw-trace`, trace reconstruction and processing run first. With `--country-controls`, the additional country controls run last.

Optional inspection of the compressed operating-network files requires the additional metadata dependencies:

```text
python -m pip install -r requirements-metadata.txt
python code/inspect_response_metadata.py --networks
```

This inspection reads the network files without running a power-system optimisation.

## Inputs and provenance

The package combines country-level planning inputs with workload observations and service assumptions. Country statistics, delivery envelopes, provider quotes and temporal-context sources are identified in `model/reference/tables/source_registry.csv`. Workload and supporting evidence include Eurostat enterprise indicators, Microsoft Azure inference traces, Anthropic task aggregates and paired ML.ENERGY configuration records. `EXTERNAL_DATA.md` records their source identities, access routes, coverage and reuse terms.

The supplied Azure code trace is stored as lossless compressed byte chunks. Use `--raw-trace` to reconstruct the complete CSV before processing it; individual chunks may end within a CSV row. The conversation trace is a chronological subset, as documented in `EXTERNAL_DATA.md`. Observation coverage, service assumptions and scenario controls are recorded separately in the data and metadata files.

The executable model scope covers downstream calculations from the supplied response bank and processing of included observations. The original bank-generating physical networks are not included. The operating-network context in `model/operating_context/` has its own documented identity in `metadata/README.md`. Grid-delivery pressure is reported in planning year-equivalents.

## Reproducibility notes

- Use Python 3.12 and the versions pinned in `requirements.txt`.
- Keep the restored directory structure intact; scripts resolve inputs relative to the package root.
- Run the integrity check on a fresh extraction. Analysis commands overwrite generated numerical outputs and create logs, so use a separate copy when comparing regenerated results with the distributed files.
- The archive index in `restore.zip` verifies the matching GitHub and Zenodo files; `FILE_MANIFEST.csv` verifies their restored contents.
- Numerical results and source arrays support the manuscript analyses. Publication layouts are outside the executable workflow.

## Data archive and citation

Please cite the associated manuscript and the accompanying data record, [DOI: 10.5281/zenodo.24644662](https://doi.org/10.5281/zenodo.24644662). This DOI identifies the data archives used by the package. The [all-versions DOI](https://doi.org/10.5281/zenodo.21508368) links the archive's version history. `CITATION.cff` provides machine-readable authorship and repository information.

## Licence

Code is released under the MIT Licence (`LICENSE`). Author-owned processed data and figure/table source data are released under CC BY 4.0 (`LICENSE-DATA.txt`), unless otherwise identified. Reused third-party material retains its original terms, documented in `EXTERNAL_DATA.md` and `licenses/`.

## Contact

Correspondence: Qi Wang ([wangqi@seu.edu.cn](mailto:wangqi@seu.edu.cn)) and Wei He ([wei.4.he@kcl.ac.uk](mailto:wei.4.he@kcl.ac.uk)).
