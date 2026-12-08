# Replicating and Extending GE-BiGRU for Cyberattack Detection (HAI 21.03)

DAI 501 Mathematical and Scientific Programming, Abdullah Al Salem University.
F. AlHayek, F. Aldousari.

We replicate GE-BiGRU (Kwon et al., 2026), a graph-enhanced bidirectional GRU that predicts the
next second of 79 sensor channels and flags attacks by prediction error, on the public
[HAI 21.03](https://github.com/icsdataset/hai) dataset, and test three extensions.
All models are trained on normal data only; thresholds are chosen on validation (test1) and
scored once on test2–5 (45 attacks) with eTaPR.

## Results (mean ± std over seeds 0, 1, 2)

| Model | TaP | TaR | F1 | Attacks detected |
|---|---|---|---|---|
| Bi-GRU+GNN (paper, best of several runs) | 0.940 | 0.909 | 0.924 | 44/45 |
| Bi-GRU, no graph | 0.982 | 0.855 | 0.914 ± 0.012 | 42.0/45 |
| Bi-GRU+GNN, plant graph | 0.986 | 0.783 | 0.873 ± 0.004 | 39.0/45 |
| + A: top-k z-score | 0.990 | 0.832 | 0.904 ± 0.012 | 42.0/45 |
| + B: summed graph | 0.985 | 0.842 | 0.908 ± 0.003 | 41.0/45 |
| + B: difference input | 0.972 | 0.858 | 0.911 ± 0.012 | 42.0/45 |
| + C v1: loop controllers | 0.972 | 0.848 | 0.906 ± 0.006 | 42.0/45 |
| + C v2: staged (seed 0 only) | 0.992 | 0.702 | 0.822 | 37/45 |

Every contribution beats the plant-graph model on every seed; none goes beyond the Bi-GRU without a graph.

## Repository layout

| Folder | Notebook | What it does |
|---|---|---|
| `1. Replication/` | `dai-bi-gru1-1.ipynb` | EDA, cleaning, preprocessing; trains Bi-GRU, Bi-GRU+GNN, GRU+GNN on seeds 0–2 |
| `Contribution A/` | `dai-bi-gru1-2a.ipynb` | Top-k z-score anomaly score applied to the 9 replication models (no retraining) |
| `Contribution B/` | `dai-bi-gru1-2b-v.1.ipynb` | Summed plant graph A + \|C\|·[\|C\| ≥ 0.7] |
| | `dai-bi-gru1-2b-v.2.ipynb` | Difference input [X, X − ÂX] |
| `Contribution C/` | `dai-bi-gru1-2c-v.1.ipynb` | v1: one GRU controller per control loop + Bi-GRU plant |
| | `dai-bi-gru1-2c-v.2.ipynb`, `v2-full-run.ipynb` | v2: staged controllers and plant (early-stopped / full 150 epochs) |
| `Report/` | `main.tex` | IEEE-style report and all its figures |
| `z. arch_all/` | `*.tex` | TikZ sources of the architecture figures |

Each `results*/` folder holds the per-run results (`result_*.json`, summary `*.csv`) and figures.
The per-channel error arrays (`*.npz`, ~160 MB each) and model checkpoints (`*.pt`) are not
included because of their size.

## Running the notebooks

The notebooks were run on Kaggle (2 × NVIDIA T4) and read the dataset from `/kaggle/input`.
To run them elsewhere, download HAI 21.03 from <https://github.com/icsdataset/hai> and point the
data path in the first cells to it. Contribution notebooks load the replication results, so run
`1. Replication` first. The seed settings are in the "device, seeds, settings" cell
(`SEEDS`, `B_EXTRA_SEEDS`).

## References

- Kwon et al., GE-BiGRU (2026); original code: <https://github.com/dongwooky/GE-BiGRU>
- Shin et al., HAI dataset: <https://github.com/icsdataset/hai>
