# Dementia Classification on OASIS-1 with MobileNetV3-Small and CBAM

Code and results for the paper:

> Afilia Rahmadani, Herdito Ibnu Dewangkoro, Esti Suryani.
> *Dementia Classification Based on MRI Images Using MobileNetV3-Small and Convolutional Block Attention Module (CBAM).*
> International Journal of Advances in Data and Information Systems (IJADIS), 2026.

## What this study does

Binary classification of Non-Demented (CDR = 0) versus Demented (CDR > 0) subjects from
T1-weighted brain MRI in OASIS-1, using MobileNetV3-Small. The Squeeze-and-Excitation (SE)
attention in the network's bottleneck blocks is replaced by a Convolutional Block Attention
Module (CBAM) in four variants, and the five configurations are compared on model size and
validation performance.

| Config | Attention module | Parameters |
|---|---|---|
| K1 | SE, channel (baseline, r = 4) | 1,519,906 |
| K2 | CBAM, spatial only | 1,059,148 |
| K3 | CBAM, channel only (r = 16) | 1,171,434 |
| K4 | CBAM, spatial → channel (r = 16) | 1,172,316 |
| K5 | CBAM, channel → spatial (r = 16) | 1,172,316 |

Evaluation uses five-fold `StratifiedGroupKFold` cross-validation grouped by subject
(seed 42), giving 5 configurations × 5 folds = 25 training runs.

## Data

The MRI data are **not** redistributed here. OASIS-1 is publicly available and must be
obtained directly from the OASIS project:

- https://www.oasis-brains.org

This repository contains only the subject-level fold assignment and the study's own outputs.

### Cohort

235 subjects: 135 Non-Demented (CDR = 0) and 100 Demented (CDR > 0; 70 at CDR 0.5,
28 at CDR 1, 2 at CDR 2). Each subject contributes one coronal mid-slice.

## Repository layout

```
data/
  folds.csv                        subject_id, label, cdr, validation_fold (235 rows)
notebooks/
  training_mobilenetv3_cbam.ipynb  the 25 training runs and their evaluation
results/
  per_subject_predictions_K5.csv   per-subject validation predictions for K5
docs/
  data_availability.md             the statement used in the manuscript
requirements.txt
```

See `TODO_BEFORE_UPLOAD.md` for the files that still have to be added before this
repository is released.

## Preprocessing

Each OASIS-1 volume is processed in this order:

1. Skull stripping with HD-BET 2.0.1 (test-time augmentation off, tile step 0.5).
2. N4 bias-field correction (SimpleITK; B-spline order 3, shrink factor 4).
3. Coronal mid-slice extraction at the middle of the brain extent along the
   anterior–posterior axis.
4. Cropping to the brain, resizing to 224 × 224, and replication to three channels.
5. Per-fold standardisation using brain pixels of that fold's training subjects only,
   so no statistics leak from the validation subjects.

The output is a folder of PNG slices plus a `manifest.csv` with the columns
`subject_id`, `label` and `image_path`, and a `fold_{k}.json` with that fold's
normalisation statistics. The training notebook starts from these files.

## Training settings

| Setting | Value |
|---|---|
| Optimizer / learning rate | AdamW / 1e-4 (10 warm-up epochs from 1e-5) |
| Weight decay; batch size; epochs | 0.01; 16; 150 |
| Dropout; gradient clipping | 0.5; maximum norm 1.0 |
| Loss | Cross-entropy, label smoothing 0.1, class weights 0.8704 (ND) and 1.1750 (D) |
| Augmentation (training only) | Random affine (rotation ≤ 20°, translation ≤ 12%, scale 0.85–1.15); horizontal flip (p = 0.5) |
| Checkpoint selection | Highest validation F1-score after epoch 10 (ties: lower validation loss) |
| Input | 224 × 224 × 3; per-fold brain-pixel standardisation |
| Random seed | 42 |

Early stopping was not used. All 25 runs used the same hardware and software environment.

## How to reproduce

1. Download OASIS-1 from https://www.oasis-brains.org and run the preprocessing steps above.
2. Install the dependencies: `pip install -r requirements.txt`
3. Open `notebooks/training_mobilenetv3_cbam.ipynb`, set the paths at the top of Cell 2,
   and run the cells in order.

Training all 25 runs takes several hours on a single GPU. The notebook writes one JSON
and one per-epoch CSV for each run, then builds the summary tables and figures.

Results will not match the paper bit for bit on different hardware or library versions:
cuDNN kernel selection and GPU reduction order are not identical across machines.

## Licence

Code in this repository is released under the MIT Licence (see `LICENSE`).
The OASIS-1 data are subject to the OASIS project's own terms.

## Citing

If you use this code, please cite the paper above. See `CITATION.cff`.
