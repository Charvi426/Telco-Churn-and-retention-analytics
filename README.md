# Telco Customer Retention & Churn Analysis

Customer segmentation, retention analysis, and churn prediction on the IBM
Telco Customer Churn dataset (7,043 customers). Pipeline: **pandas** (clean) →
**MySQL** (EDA via SQL) → **matplotlib/seaborn** (plots) → subscription-adapted
**RFM segmentation** → **scikit-learn** (churn model + CLV + risk/value
segments) → a **Power BI** dashboard.

## Prerequisites

- Python 3.12+ (packages in `requirements.txt`, includes JupyterLab/ipykernel)
- MySQL Server running locally, with a root password you know
- Power BI Desktop (only needed for the dashboard step)

## 1. Setup

```powershell
python -m pip install -r requirements.txt
```

Create a `.env` file in the project root (already present if you're continuing
this project — skip if so) with your MySQL credentials:

```
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=<your password>
MYSQL_DB=telco_churn
```

`.env` is gitignored — never commit it. `scripts/utils_db.py` reads it at
runtime; nothing else in the codebase hardcodes credentials.

## 2. Run the pipeline

The pipeline lives entirely as Jupyter notebooks in `notebooks/` (the
original numbered `.py` scripts were removed once the notebooks covered the
same ground). `scripts/` only keeps the two shared helper modules the
notebooks import at runtime — `plot_style.py` and `utils_db.py` — nothing
runnable on its own. All charts render inline in the notebooks; nothing gets
written to disk as separate image files.

Notebook filenames don't carry step numbers, so **run them in this order**
(this is the one thing alphabetical order in a file browser won't get right
for you — e.g. `churn_clv_model.ipynb` sorts before `clean_data.ipynb`
alphabetically but must run after it):

| Order | Notebook | Should produce | If it fails |
|---|---|---|---|
| 1 | `clean_data.ipynb` | `Wrote 7043 rows to ...cleaned_telco.csv`, no assertion errors | Check the raw CSV wasn't moved/renamed |
| 2 | `load_to_mysql.ipynb` | `Loaded 7043 rows into customers table` | MySQL service not running, or bad `.env` credentials — see below |
| 3 | `eda_plots.ipynb` | 13 charts rendered inline, ends with `Top 20% of customers by spend generate 53.7% of total revenue` | MySQL connection error — same checklist as above |
| 4 | `segmentation.ipynb` | Segment counts summing to 7043, churn rate ranging ~8%–60% across segments | — |
| 5 | `churn_clv_model.ipynb` | ROC-AUC ~0.84 for both models, quadrant counts summing to 7043 | Takes ~30-60s (cross-validation) — this is normal, not a hang |
| 6 | `load_analytics_to_mysql.ipynb` | `Exported 7043 rows to ...powerbi_dashboard_data.csv` | Needs steps 4 and 5 already run |

```powershell
python -m ipykernel install --user --name python3 --display-name "Python 3 (DA_Project)"  # one-time
jupyter lab notebooks/
```

Each notebook locates the project root automatically (walks up from the
working directory looking for `requirements.txt`), so it works regardless of
where Jupyter's cwd ends up.

To re-run a notebook non-interactively (e.g. after changing something
upstream), from the project root:

```powershell
python -m nbconvert --to notebook --execute --inplace notebooks/eda_plots.ipynb
```

**Note:** on this machine, invoking `jupyter nbconvert` directly sometimes
hits `[WinError 4551] An Application Control policy has blocked this file` —
a Windows security policy blocking the `jupyter.exe` launcher shim specifically.
The workaround above (`python -m nbconvert ...`) routes through the already-trusted
Python interpreter instead and avoids it.

**Note:** `scripts/plot_style.py` detects whether it's running inside a
notebook kernel and only forces the headless `Agg` matplotlib backend when
it's *not* (i.e. when run as a plain script) — inside a notebook it leaves
the backend alone so charts render inline. If you ever see plots not
displaying in a notebook, check that this detection didn't get bypassed by
some other backend-forcing import running first.

**MySQL connection troubleshooting:** if any MySQL-dependent notebook errors,
first check the service is running:

```powershell
Get-Service -Name "*mysql*"
```

If it's stopped: `Start-Service MySQL80`. If credentials are wrong, edit `.env`
and re-run.

**`PermissionError` on `powerbi_dashboard_data.csv`:** this means something has
the file open and locked — usually Excel (if you opened the CSV to peek at it)
or, less commonly, Power BI Desktop mid-import. Close whatever has it open and
re-run `load_analytics_to_mysql.ipynb`. Power BI Desktop itself can usually
stay open — it only locks the file transiently during Get Data/Refresh, not
continuously.

## 3. Power BI dashboard

Built and complete — 4 pages (Executive Overview, Retention Drivers,
Segmentation, Churn Risk & CLV) on top of `data/powerbi_dashboard_data.csv`.
`powerbi/BUILD_GUIDE.md` and `powerbi/measures.dax` (the spec and DAX used to
build it) were removed after the dashboard was finished — if you need to
rebuild from scratch or extend it, the data source (`vw_dashboard` MySQL view
→ `data/powerbi_dashboard_data.csv`) is still generated by
`notebooks/load_analytics_to_mysql.ipynb`.

If you change anything upstream (re-clean data, retrain the model, etc.),
re-run `load_analytics_to_mysql.ipynb` to refresh `powerbi_dashboard_data.csv`,
then hit **Refresh** in Power BI.

<img width="1272" height="715" alt="image" src="https://github.com/user-attachments/assets/40b6db10-325c-42d5-973c-c6e88a01490c" />
<img width="1277" height="712" alt="image" src="https://github.com/user-attachments/assets/91b8a646-fd3e-4d9b-aab2-18c025e5a477" />
<img width="1280" height="712" alt="image" src="https://github.com/user-attachments/assets/a33e9374-a870-449a-9a67-ea8e89e35ae1" />
<img width="1281" height="720" alt="image" src="https://github.com/user-attachments/assets/6956432c-ed62-4b1f-8a70-b534090127bd" />


## Project structure

```
DA_Project/
├── WA_Fn-UseC_-Telco-Customer-Churn.csv   raw data (untouched)
├── .env                                    MySQL credentials (gitignored)
├── requirements.txt
├── data/                                   pipeline outputs (CSV)
├── sql/                                    schema + documented EDA queries
├── notebooks/                              the pipeline -- run in the order listed in "Run the pipeline" above
│   ├── clean_data.ipynb
│   ├── load_to_mysql.ipynb
│   ├── eda_plots.ipynb                     20 charts across these 3 notebooks (13+2+5), all rendered
│   ├── segmentation.ipynb                  inline -- no separate image files are written to disk
│   ├── churn_clv_model.ipynb
│   └── load_analytics_to_mysql.ipynb
├── scripts/                                shared helpers the notebooks import: plot_style.py, utils_db.py
└── powerbi/                                empty -- dashboard is built; see "Power BI dashboard" below
```

## Known limitations (documented, not bugs)

- This is a single snapshot, not a transaction log — RFM's Recency/Frequency
  are subscription-adapted (tenure / service count), not literal purchase-date
  RFM. See the markdown cells at the top of `notebooks/segmentation.ipynb`
  for why.
- Projected CLV uses a transparent tenure-based heuristic, not a survival or
  BG/NBD model — the data doesn't support a rigorous probabilistic estimate.
- `ncr_ride_bookings.csv` in the project root is a leftover from an earlier,
  abandoned direction (99% one-time customers, unsuitable for retention
  analysis) — unused by the current pipeline, safe to ignore or delete.
