# Before you publish this repository

Three things are missing, and only you can supply them. Each one is listed here so that
nothing in the repository claims more than it contains.

## 1. Per-fold results of the final run

`results/` currently holds only the per-subject predictions for K5. The per-fold metrics
behind Table 5 of the manuscript are not here.

The archive `hasil_runs.zip` from 22 October 2026 was checked against Table 5 and **does
not match it**. For example, that archive gives K1 a mean accuracy of 0.7532 and a mean
F1-score of 0.7485, while Table 5 reports 0.7915 and 0.7739. It is an earlier run, so it
must not be published as the paper's results.

Export from the Kaggle run that produced Table 5:

- `results/per_fold_metrics.csv` — one row per configuration and fold, with accuracy,
  precision, recall, specificity and F1-score.
- `results/per_epoch/` — the per-epoch training logs, if you want them included.

Then check that the per-configuration means equal the values in Table 5 before uploading.

## 2. Preprocessing code

`README.md` describes the preprocessing steps, but the code that performs them is not in
this repository. The training notebook starts from an already-prepared `manifest.csv`.

Add your preprocessing notebook or script as `notebooks/01_preprocessing.ipynb`, or remove
the preprocessing section from the data availability statement so that the statement matches
what is actually released.

## 3. Exact library versions

`requirements.txt` currently carries the versions printed in Table 3 of the manuscript.
These were not verified against the environment that actually ran the training, and your
local PyTorch build (2.13.0+cpu) is not the one used on Kaggle.

Run Cell 1 of `notebooks/training_mobilenetv3_cbam.ipynb` on Kaggle. It prints the Python,
PyTorch, torchvision and scikit-learn versions and the GPU name. Copy those into
`requirements.txt`, into Table 3, and into the data availability statement.

## Also worth checking

- **OASIS terms.** `data/folds.csv` carries each subject's CDR, which is an OASIS clinical
  variable. Confirm that the OASIS data use terms allow you to publish it before you upload.
  If not, drop the `cdr` column: the fold assignment and the labels are enough to reproduce
  the split.
- **Model weights.** The `.pt` checkpoints are deliberately not included. If you want them,
  Zenodo accepts large files, but GitHub does not.
