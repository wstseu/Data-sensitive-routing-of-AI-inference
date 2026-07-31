# External data and model sources

This package includes the processed inputs used by the manuscript. The full third-party source datasets remain available from their original providers:

- Eurostat enterprise AI adoption: https://ec.europa.eu/eurostat/databrowser/view/isoc_eb_ai/default/table
- Eurostat gross value added: https://ec.europa.eu/eurostat/databrowser/view/nama_10_a10/default/table
- European Commission AI Continent Action Plan: https://digital-strategy.ec.europa.eu/en/ai-continent-action-plan
- European grids documentation: https://energy.ec.europa.eu/topics/infrastructure/european-grids_en
- National Energy and Climate Plans: https://energy.ec.europa.eu/strategy/energy-union/national-energy-and-climate-plans_en
- ENTSO-E TYNDP 2024: https://www.entsoe.eu/outlooks/tyndp/2024/
- IEA Energy and AI: https://www.iea.org/reports/energy-and-ai
- U.S. EIA hourly load API: https://api.eia.gov/v2/electricity/rto/region-data/data/
- China hourly provincial load record: https://zenodo.org/records/8322210
- PyPSA-Eur model repository and archive: https://github.com/PyPSA/pypsa-eur and https://doi.org/10.5281/zenodo.3520874

Large solved PyPSA-Eur network files are not redistributed here. The repository contains the reduced country-level response tables and diagnostics needed to reproduce the manuscript figures and tables. Users who want to rerun the full power-system solve can replace the processed response tables with newly solved PyPSA-Eur outputs through code/compute_component_requirements.py.
