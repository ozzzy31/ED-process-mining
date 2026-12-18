# Patient Treatment in the Emergency Department: Process Mining Analysis

Code for the Business Information Systems project (University of Milan, exam call 18.12.2026).

The notebook `ED_process_mining.ipynb` contains the full analysis, organised as a Knowledge Uplift Trail:

1. Preprocessing pipeline (cleaning and filtering)
2. Performance analysis
3. Process discovery and conformance checking
4. Improvements

## How to run

```bash
pip install -r requirements.txt
# Graphviz is also needed for the PM4Py model images (e.g. `apt install graphviz` or `brew install graphviz`)
jupyter notebook ED_process_mining.ipynb
```

The event log (`dataset_for_exam.csv`) is anonymised but **not public**, so it is not included in this repository.
Place it next to the notebook to run the analysis. Figures produced by the notebook are in `figures/`.
