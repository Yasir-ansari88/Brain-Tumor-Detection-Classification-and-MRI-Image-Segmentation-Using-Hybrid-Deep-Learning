# Brain Tumor Detection, Classification and MRI Image Segmentation Using Hybrid Deep Learning

**Technology:** Data Science & Machine Learning

> **Disclaimer:** This project is a research prototype. All outputs (class predictions, tumor masks, area estimates, confidence scores, visual explanations) are **research findings, not verified clinical diagnoses**. It must not be used for medical decision-making.

---

## 1. Project Overview

This project develops an MRI analysis prototype that identifies supported brain tumor categories and segments affected regions using annotated medical images.

The system is designed to:

- Preprocess and augment MRI scans
- Compare classification and segmentation approaches (classical/baseline, CNN, hybrid and U-Net style models)
- Evaluate performance using **patient-level splits** wherever possible
- Display tumor masks, estimated affected image area, confidence scores and visual explanations of predictions
- Support scan uploads, result visualization and downloadable assessment reports through an interactive interface
- Investigate classification errors, segmentation quality and generalization across available datasets
- Clearly communicate that its outputs are research findings rather than verified clinical diagnoses

---

## 2. Dataset

### 2.1 Primary dataset: Figshare Brain Tumor Dataset (Jun Cheng)

| Property | Details |
|---|---|
| Source | Figshare, "brain tumor dataset" by Jun Cheng |
| DOI | [10.6084/m9.figshare.1512427](https://doi.org/10.6084/m9.figshare.1512427) |
| Page | https://figshare.com/articles/dataset/brain_tumor_dataset/1512427 |
| Modality | T1-weighted contrast-enhanced MRI |
| Size | 3064 slices from 233 patients |
| Classes | Meningioma (label 1), Glioma (label 2), Pituitary tumor (label 3) |
| Format | MATLAB v7.3 `.mat` files (HDF5), one slice per file |
| Annotations | Tumor mask and tumor border for every slice |
| Typical image size | 512 x 512 (some slices are 256 x 256) |

Approximate class distribution as described by the dataset authors (verify against our own audit in `audit_output/audit_summary.csv`):

| Class | Slices | Patients |
|---|---|---|
| Meningioma | 708 | 82 |
| Glioma | 1426 | 89 |
| Pituitary | 930 | 62 |

### 2.2 Structure of each `.mat` file

Every file contains one struct `cjdata` with the fields:

| Field | Description |
|---|---|
| `image` | MRI slice (2D array) |
| `label` | Tumor type: 1 = meningioma, 2 = glioma, 3 = pituitary |
| `PID` | Patient identifier |
| `tumorMask` | Binary mask of the tumor region |
| `tumorBorder` | Coordinates of the tumor boundary |

Reading example (`h5py` is required because the files are MATLAB v7.3, `scipy.io.loadmat` will not work):

```python
import h5py, numpy as np

with h5py.File("1.mat", "r") as f:
    d = f["cjdata"]
    image = np.array(d["image"])
    label = int(np.array(d["label"]).flatten()[0])
    mask  = np.array(d["tumorMask"])
    pid   = "".join(chr(int(c)) for c in np.array(d["PID"]).flatten())
```

### 2.3 Known limitations of the dataset

- Only three tumor classes; there is **no "no tumor" class**.
- **No scanner metadata** (manufacturer, field strength, etc.) is stored in the files. Acquisition variation is studied through proxy variables (image matrix size and intensity range), see Week 03.
- Multiple slices belong to the same patient, so **splits must be done by patient** to avoid data leakage.
- A single imaging sequence (T1-CE) and a single source limit how well results generalize to other scanners, sequences and hospitals.

### 2.4 Citation

> Cheng, J. et al. *Enhanced Performance of Brain Tumor Classification via Tumor Region Augmentation and Partition.* PLoS ONE, 2015.
> Dataset: Cheng, J. *brain tumor dataset.* Figshare. DOI: 10.6084/m9.figshare.1512427

---

## 3. Project Roadmap and Status

| Week | Task | Status |
|---|---|---|
| 01 | Dataset inventory and audit (manifest, patient IDs, annotation coverage, image-mask alignment, exclusions) | Done |
| 02 | Patient-disjoint splits, resizing, intensity normalization and augmentation pipeline | Done |
| 03 | Class frequencies, mask sizes, scanner/acquisition variation, annotation anomalies, manual review | Done |

---

## 4. Work Completed

### Week 01: Dataset audit
Notebook: `dataset_audit.ipynb` (script version: `dataset_audit.py`)

- Inventory of every `.mat` file, with patient ID, tumor type and mask location
- Quality checks: unreadable files, missing patient ID, invalid label, image-mask shape mismatch, empty mask, blank image, NaN values, patient with conflicting tumor types
- Overlay images (MRI, mask, overlay) per class for visual alignment checks
- Outputs in `audit_output/`: `manifest.csv`, `exclusions.csv`, `audit_summary.csv`, `audit_report.md`, `overlays/`

### Week 02: Splits and preprocessing pipeline
Notebook: `week2_splits_preprocessing.ipynb`

- Patient-disjoint train/val/test split (70/15/15), stratified by tumor type, fixed seed; verified with assertions that no patient appears in more than one split
- Preprocessing: resize to 256 x 256 (bilinear for images, nearest-neighbour for masks), per-scan percentile clipping and [0, 1] scaling, z-score normalization with mean and std **fit on training scans only**
- Augmentation (training split only): flip, rotation, scaling, translation using one shared transform for image and mask, plus brightness, contrast and light noise on the image only
- Verification: same seed gives identical output, masks stay binary, validation and test pipelines are deterministic
- Outputs in `week2_output/`: `splits/` (train, val, test manifests and summary), `grids/` (before/after image grids), `norm_stats.json`, `pipeline_config.json`, `week2_report.md`

### Week 03: Data characterization
Notebook: `week3_data_characterization.ipynb`

- Class frequencies, imbalance ratio and per-split class mix
- Mask-area histograms and boxplots by class, tumor location and connected components
- Acquisition variation using proxy variables (matrix size, intensity range), and class-versus-matrix association check
- Representative slices (small, median, large tumors) per class
- Annotation anomaly flags: empty mask, tiny mask, area outlier, multi-component, border mask, intensity outlier, low contrast inside mask
- Manual review sheet (`review_log.csv`) with contact sheets, and documented sampling decisions
- Outputs in `week3_output/`: `plots/`, `review/`, `slice_features.csv`, `week3_slice_table.csv`, `week3_report.md`

---

## 5. Repository Structure

```
.
├── README.md
├── dataset_audit.ipynb               # Week 01
├── dataset_audit.py                  # Week 01 (script version)
├── week2_splits_preprocessing.ipynb  # Week 02
├── week3_data_characterization.ipynb # Week 03
├── audit_output/                     # Week 01 outputs
├── week2_output/                     # Week 02 outputs
├── week3_output/                     # Week 03 outputs
└── data/                             # raw .mat files (not tracked in git)
```

Large files (the raw dataset, cached features, model weights) should be kept out of version control (add them to `.gitignore`).

---

## 6. Setup and Usage

### 6.1 Environment

```bash
conda create -n brain python=3.11 -y
conda activate brain
pip install numpy pandas matplotlib scikit-learn h5py opencv-python-headless tabulate jupyter ipykernel
python -m ipykernel install --user --name brain
```

If you see `numpy.dtype size changed, may indicate binary incompatibility` when importing `h5py`, fix it with:

```bash
pip install "numpy<2"
pip install --upgrade --force-reinstall h5py
```

and restart the kernel.

### 6.2 Get the data

1. Download the dataset from the Figshare page above (several zip parts).
2. Extract all `.mat` files into one folder, for example `data/mat_files/`.
3. Check that there are 3064 files.

### 6.3 Run the notebooks in order

1. `dataset_audit.ipynb`: set `DATA_DIR` to the `.mat` folder. Produces `audit_output/manifest.csv`.
2. `week2_splits_preprocessing.ipynb`: set `MANIFEST` (and `DATA_DIR_OVERRIDE` if the data folder moved). Produces the split manifests and preprocessing config.
3. `week3_data_characterization.ipynb`: same paths. Fill in `week3_output/review/review_log.csv` manually, then run the last sections.

The notebooks can also be run on Google Colab by mounting Google Drive and pointing `DATA_DIR` to the extracted `.mat` files.

---

## 7. Evaluation Plan

- **Splits:** patient-level only; no slice from a test patient is ever seen in training
- **Classification metrics:** accuracy, balanced accuracy, per-class precision/recall/F1, confusion matrix, ROC-AUC (one-vs-rest)
- **Segmentation metrics:** Dice, IoU, precision/recall at pixel level, plus per-class and per-tumor-size breakdown
- **Error analysis:** misclassified and poorly segmented slices grouped by class, tumor size, matrix size and anomaly flags
- **Generalization:** test the classifier on an independent dataset where possible and report the drop in performance honestly
- **Calibration:** reliability of confidence scores

---

## 8. Ethical Use and Limitations

- Outputs are research findings, not clinical diagnoses.
- The system only knows the tumor categories present in training data; it cannot recognize other conditions and may produce confident but wrong predictions on unfamiliar scans.
- Performance on a single-source dataset may overestimate real-world performance.
- Uploaded scans in any app built on this work should be de-identified and handled according to privacy requirements.

---
