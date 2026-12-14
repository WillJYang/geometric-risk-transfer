# Asymmetric Geometric Transfer for Cross-Country Financial Risk Forecasting

We match recent risk patterns in Japan and the UK to U.S. history, then forecast six-sector return covariances for four successive 10-session periods.

## Data

The ZIP submitted on Gradescope includes the `data/` folder. We do not commit it to the GitHub repository because some of the data are licensed through WRDS.

Place the supplied private `data/` folder next to `code/`. Three country files (`.npz`) for training and evaluation. Three CSVs for the frozen PHATE map and historical U.S. directions.

Original source — FTSE daily total-return indices from LSEG Datastream via WRDS (`tr_ds_equities.ds2indexdata`, field `ri`). Local-currency log returns for financials, industrials, basic materials, consumer discretionary, consumer staples and health care.

## Run

From the repository root with Python 3.12.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name python3
python -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 \
  --output-dir outputs code/01_results.ipynb code/02_figures.ipynb
```

Or run both notebooks in order in Jupyter.

1. [Results](code/01_results.ipynb) trains and evaluates all models. Country tables in `outputs/compact_results.tex`, full results and comparisons in `outputs/*.csv`. Neural seeds 0, 1 and 2.
2. [Figures](code/02_figures.ipynb) draws the schematic, U.S. map and two Japan examples in `outputs/figures/`.

U.S. fitting 2000–2015, selection 2016–2019. Exploratory evaluation 2020–2025. Keep licensed data and generated outputs private.


## Acknowledgement

For the project, we used LLM tools to help with parts of code implementations and organizations, polish and format writing, and clarify ideas from relevant papers. The research question, methodology and experiment design, and findings are our own, and all AI-assisted code was reviewed and verified by us.