# Results

## What is here

### `per_subject_predictions_K5.csv`

Validation predictions for configuration K5 (CBAM, channel → spatial), one row per subject,
pooled over the five validation folds. K5 was retrained once for the error analysis in
Section 3.3 of the manuscript.

| Column | Meaning |
|---|---|
| `subject_id` | OASIS-1 subject identifier |
| `validation_fold` | the fold in which this subject was in the validation set (1–5) |
| `cdr` | Clinical Dementia Rating (0, 0.5, 1, 2) |
| `y_true` | 0 = Non-Demented, 1 = Demented |
| `y_pred` | predicted class |
| `prob_demented` | predicted probability of the Demented class |

These counts match the confusion matrix reported for K5 in the manuscript:
86 true positives, 14 false negatives, 47 false positives, 88 true negatives.
Of the 14 false negatives, 13 are subjects with CDR 0.5 and one with CDR 1.

## What is missing

The per-fold metrics behind Table 5 are not in this repository yet. See
`../TODO_BEFORE_UPLOAD.md`.
