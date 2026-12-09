# Calibrated open-set intrusion detection on TRUSTLab

Code and per-run results for the paper *"Early Detection of Unseen Malicious IoT Activity Using Calibrated Open-Set Intrusion Detection"*.

One notebook, `trustlab_pipeline.ipynb`, runs everything: archive recovery, data cleaning, the RF/XGBoost baselines (RQ1),
the leave-one-family-out conformal cascade (RQ2, RQ3), and the summary tables and Figs. 2–3.

## What the code does

| Stage | Notebook part | Question |
|---|---|---|
| Recover truncated archive and clean the data | 1–2 | Is the data usable? Conflicting vectors are removed, duplicates are flagged, sessions are built |
| Baselines | 3 | RQ1: how much do duplicates, port features and the split protocol change the scores? |
| Conformal cascade | 4 | RQ2: can a family unseen in training be flagged UNKNOWN? RQ3: does the false-alarm target hold on a later session? |
| Tables and figures | 5–6 | Regenerates Tables I–III and Figs. 2–3 from the result files |

**Detector.** XGBoost predicts a class. Two conformal p-values then decide whether to trust it: a Mondrian (class-conditional) p-value
from the classifier, and a p-value from an Isolation Forest fitted on Benign flows only.
A flow predicted Benign becomes UNKNOWN if `p_X <= alpha_X` or `p_IF <= alpha_IF`; a flow predicted as attack `c` becomes UNKNOWN if its
Mondrian p-value for `c` is `<= alpha_X`.

**Data split.** Per class, in time order: 64% FIT (training), 16% CAL (calibration), 20% TEST. One of the 15 attack families is
removed from FIT and CAL in turn and appears only in TEST.

## Repository contents

```
trustlab-openset-ids/
├── trustlab_pipeline.ipynb     the whole pipeline
├── README.md
└── results/                    per-run results behind every table and figure
    ├── baseline_results.csv
    ├── baseline_per_class.csv
    ├── cascade_results.csv
    ├── cascade_auroc.csv
    └── cascade_partition.txt
```

## Requirements

Python 3 with `numpy`, `pandas`, `pyarrow` (parquet), `scikit-learn`, `xgboost`, `matplotlib` and Jupyter.
CPU only; 24 GB RAM is enough. The first code cell prints the library versions used in your run.

```bash
pip install numpy pandas pyarrow scikit-learn xgboost matplotlib jupyter
```

## Data

The TRUSTLab dataset is **not** included and must not be redistributed. Download it from the original
authors (Villafranca, Tasic and Cano, *Front. Comput. Sci.*, 2026, doi:10.3389/fcomp.2026.1803271) and put the
`*.csv.gz` files in `data/TRUSTLab/` (sub-folders are fine). The raw files are only read, never modified.

The PortScan archive is truncated at the source; part 1 of the notebook recovers the intact rows into
`work/PortScan_recovered.csv.gz` and uses that file instead.

## Running the full pipeline

1. Set `DATA_DIR` and `WORK_DIR` in the first code cell.
2. Set `QUICK_MODE = True` for a 1-seed smoke test, or `False` to reproduce the paper (seeds 0, 1, 2).
3. Run the cells top to bottom. Each stage skips work whose output already exists, so a run can be stopped and resumed.
   Set `REDO_CLEANING`, `REDO_BASELINE` or `REDO_CASCADE` to recompute a stage.

Run the first code cell **once** per kernel: it changes the working directory to `WORK_DIR`, and running it again with a relative
`WORK_DIR` moves into a nested folder.

Approximate run time on a CPU laptop: cleaning 10–20 min, baselines 1–3 h, cascade 1–2 h.

## Reproducing the tables and figures without the dataset

1. Copy the five files in `results/` into `WORK_DIR` (default `work/`). Keep the file names unchanged.
2. Make sure `QUICK_MODE = False`, restart the kernel and run the first code cell once.
3. Run the cells of parts 5 and 6 one by one, in order. **Do not use "Run All"**: parts 1–4 read the dataset and fail without it.

Parts 5 and 6 only read these files:

| File | Content |
|---|---|
| `baseline_results.csv` | one row per split × feature set × model × seed (Table II) |
| `baseline_per_class.csv` | per-class F1 of every baseline run |
| `cascade_results.csv` | FAR, DR, UDR, UDR_unk and Macro-F1 for every (α_X, α_IF) setting, held-out family and seed (Table III, Figs. 2–3, RQ3) |
| `cascade_auroc.csv` | AUROC, Benign vs held-out family |
| `cascade_partition.txt` | sessions and days in FIT / CAL / TEST |

### Check that it worked

The operating-point table in part 5.2 should show (mean over 15 families and 3 seeds):

| Configuration (α_X, α_IF) | FAR (%) | UDR (%) |
|---|---|---|
| XGBoost (0, 0) | 0.558 | 60.6 |
| Cascade (.02, .002) | 0.790 | 69.7 |
| Cascade (.05, .002) | 1.865 | 79.6 |

and the baseline table in part 5.1 should show XGBoost Macro-F1 0.9947 (random split, with ports) falling to 0.9342
(chronological split, without ports), with 27.12% of random-split test rows having an exact duplicate in training.

## Outputs (in `WORK_DIR`)

- `trustlab_clean.parquet`, `feature_list.csv`, `prep_report.txt`, `conflict_details.csv`: cleaned data and the cleaning log (Table I)
- the result files listed above
- `figures/fig_far_udr.{png,pdf}`, `figures/fig_outcome_family.{png,pdf}`, `figures/table_outcome_family.csv`

Fig. 1 (research design) is a separate diagram and is not generated by the notebook.

## Citation

Citation details will be added once the paper is published.

## License

The TRUSTLab dataset is subject to its authors' terms. A code license will be added when the repository is made public.
