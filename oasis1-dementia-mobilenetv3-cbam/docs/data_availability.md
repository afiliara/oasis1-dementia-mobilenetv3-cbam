# DATA AVAILABILITY

Paste the two paragraphs below into the manuscript. Replace `XXXXXXXX` with the Zenodo DOI,
and replace the version numbers once they have been confirmed from Cell 1 of the training
notebook (see `../TODO_BEFORE_UPLOAD.md`).

---

The MRI data analysed in this study are from OASIS-1, a publicly available cross-sectional
collection of T1-weighted brain MRI. The 235 subjects used here (135 Non-Demented with
CDR = 0 and 100 Demented with CDR > 0) were selected as described in Section 2.1. The images
are not redistributed with this work and must be obtained directly from the OASIS project at
https://www.oasis-brains.org.

The training code, the subject-level fold assignments, and the per-subject predictions used
in the error analysis are publicly available on Zenodo via the following DOI:
https://doi.org/10.5281/zenodo.XXXXXXXX. Preprocessing was performed in Python 3.14.5 using
HD-BET 2.0.1, SimpleITK 2.5.6, nibabel 5.4.2, NumPy 2.4.6, SciPy 1.17.1, scikit-image 0.26.0,
and Pillow 12.2.0. Training was performed in Python 3.12.13 using PyTorch 2.10,
torchvision 0.25.0, and scikit-learn 1.6.1, on an NVIDIA Tesla T4 GPU (CUDA 12.8) on Kaggle.
The subject-level five-fold split was generated with StratifiedGroupKFold using the random
seed 42.

---

## If you add the per-fold results and the preprocessing code

Replace the opening of the second paragraph with:

> The preprocessing and training code, the subject-level fold assignments, the per-fold
> results, and the per-subject predictions are publicly available on Zenodo via the
> following DOI: …

Do not use that wording until those files are actually in the upload.
