# Network Intrusion Detection Using Machine Learning

Group OCC2 | Quentin Chateau and Thomas Carrier | ESILV A4

The project classifies UNSW-NB15 network flows as normal or malicious. The final notebook reproduces the original internal split and evaluates the fixed configurations on an additional filtered partition.

## Reproduce the results

1. Use Python 3.12 and run `python -m pip install -r requirements.txt`.
2. Open `notebooks/notebook_week4.ipynb` in a notebook editor such as VS Code or JupyterLab with the same Python environment.
3. Run all cells in order. The notebook reads both supplied CSVs from `Datasets/` and prints the overlap checks, model and threshold comparisons, and recall by attack family. The original repository uses `Notebooks/` with an uppercase N.

The local `unsw_train.csv` (82,332 rows) corresponds to the official UNSW testing partition. The local `unsw_test.csv` (175,341 rows) corresponds to the official training partition. This project uses its own split and benchmark protocol. See the [official UNSW-NB15 project page](https://research.unsw.edu.au/projects/unsw-nb15-dataset) for the dataset and attribution.

`notebook_week3.ipynb` records the historical feature selection and model comparisons. `notebook_week4.ipynb` is the reference for the final results.
