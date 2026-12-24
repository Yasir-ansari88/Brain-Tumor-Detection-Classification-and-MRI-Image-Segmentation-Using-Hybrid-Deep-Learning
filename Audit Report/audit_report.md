# Dataset Audit Report - Brain Tumor MRI (Figshare, Jun Cheng)

## 1. Overview
- Total files scanned: **3064**
- Unique patient IDs: **233**
- Files with image + mask + label: **3064 / 3064**
- Usable files after QC: **3064**
- Excluded files: **0**

## 2. Usable counts per category
| tumor_type   |   total_files |   usable_files |   patients |   excluded |
|:-------------|--------------:|---------------:|-----------:|-----------:|
| glioma       |          1426 |           1426 |         89 |          0 |
| meningioma   |           708 |            708 |         82 |          0 |
| pituitary    |           930 |            930 |         62 |          0 |

## 3. Slices per patient (usable files)
Min / median / max: 1 / 17.0 / 38

## 4. Exclusions
No files excluded.

## 5. Image-mask alignment
Shape equality was checked for every file. Sample overlays per category are in `overlays/`.

## 6. Notes
- Dataset has 3 tumor classes (no 'no tumor' class).
- Masks are stored inside each .mat file (`cjdata/tumorMask`).
- Slices from the same patient must stay in the same split to avoid leakage.
