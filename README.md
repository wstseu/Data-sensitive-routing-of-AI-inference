# Inference routing and grid delivery pressure: reproduction bundle

Analysis code, inputs, model context and numerical results for **Sensitivity-screened inference routing reduces grid delivery pressure on AI adoption in Europe**.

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

## Download and restore

1. Download this GitHub repository (Code → Download ZIP, then extract it), or clone it.
2. Download **`source_data.zip`, `support_data.zip` and `model.zip` from the Zenodo record above**. Place them beside GitHub's `code.zip`, `data.zip` and `restore.zip`.
3. Extract `restore.zip` in that directory, retaining its `restore/` subdirectory.
4. With Python 3.12, run:

```text
python restore/unpack_package.py --output reproduction
cd reproduction
python validate_package.py
python -m pip install -r requirements.txt
python run_all.py --country-controls --raw-trace
```

The standard-library unpacker verifies all five scientific archives and the 650 restored files, and refuses to overwrite a non-empty output directory. Each archive can also be opened with a normal ZIP tool; all five must be extracted into the same directory for reproduction. GitHub alone is not the complete input dataset.

Raw-trace reconstruction requires approximately 700 MB of additional disk space; omit `--raw-trace` to use the included summaries. Analysis runs overwrite numerical outputs, so use a copy for comparisons. The restored README describes optional checks and model inspection.

## Scope, provenance and citation

The executable scope covers downstream calculations from the supplied response bank and processing of included observations. Figure source data and numerical results are provided; rendered publication figures, the standalone figure-rendering pipeline, and manuscript/SI/response documents are outside this distribution. The operating-network context is documented separately in `metadata/README.md` and is not substituted for the original bank-generating model. `RELEASE.json` identifies the package and `FILE_MANIFEST.csv` records every restored file.

Code follows the MIT licence; author-owned processed data and figure/table source data follow CC BY 4.0 unless otherwise identified. Third-party terms remain in `EXTERNAL_DATA.md` and the restored `licenses/`. See `CITATION.cff` for authorship and repository information, and cite the Zenodo data record above when using the archived data.
