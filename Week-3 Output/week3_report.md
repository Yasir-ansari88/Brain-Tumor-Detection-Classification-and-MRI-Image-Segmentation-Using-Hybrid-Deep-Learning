# Week 03 Report - Data Characterization

## 1. Class frequencies
| tumor_type   |   slices |   patients |   slice_pct |   slices_per_patient |
|:-------------|---------:|-----------:|------------:|---------------------:|
| glioma       |     1426 |         89 |        46.5 |                 16   |
| meningioma   |      708 |         82 |        23.1 |                  8.6 |
| pituitary    |      930 |         62 |        30.4 |                 15   |

Imbalance ratio (largest/smallest class): **2.01**

## 2. Mask size (% of image area)
| tumor_type   |   count |   mean |   std |   min |    5% |   50% |   95% |   max |
|:-------------|--------:|-------:|------:|------:|------:|------:|------:|------:|
| glioma       |    1426 |  2.204 | 1.543 | 0.111 | 0.38  | 1.836 | 5.262 | 9.713 |
| meningioma   |     708 |  1.776 | 1.193 | 0.097 | 0.32  | 1.521 | 4.273 | 5.806 |
| pituitary    |     930 |  0.836 | 0.628 | 0.116 | 0.206 | 0.666 | 2.015 | 4.457 |

## 3. Scanner / acquisition variation
- Scanner metadata present in files: **False** (fields found: ['PID', 'image', 'label', 'tumorBorder', 'tumorMask'])
- Proxy used: image matrix size and slice intensity range
- Matrix sizes: {'512x512': 3049, '256x256': 15}
- Class x matrix crosstab:

| tumor_type   |   256x256 |   512x512 |   All |
|:-------------|----------:|----------:|------:|
| glioma       |         0 |      1426 |  1426 |
| meningioma   |         0 |       708 |   708 |
| pituitary    |        15 |       915 |   930 |
| All          |        15 |      3049 |  3064 |

## 4. Annotation anomalies (thresholds: tiny < 100px, IQR K=3.0, |z| > 3.0)
|                     |   slices |   pct |
|:--------------------|---------:|------:|
| empty_mask          |        0 |  0    |
| tiny_mask           |        0 |  0    |
| area_outlier        |       14 |  0.46 |
| multi_component     |        0 |  0    |
| border_mask         |        0 |  0    |
| intensity_outlier   |       33 |  1.08 |
| low_contrast_inside |       22 |  0.72 |

## 5. Manual review
Slices reviewed: 69
| decision   |   count |
|:-----------|--------:|
| keep       |      69 |

## 6. Sampling decisions
- Empty masks: excluded from segmentation training
- Slices excluded after manual review: 0
- Counts before/after review:

| tumor_type   |   before |   after_review |   removed |
|:-------------|---------:|---------------:|----------:|
| glioma       |     1426 |           1426 |         0 |
| meningioma   |      708 |            708 |         0 |
| pituitary    |      930 |            930 |         0 |

- Class weights (train only): {'glioma': 0.702, 'meningioma': 1.568, 'pituitary': 1.067}
- Splits remain patient-disjoint; any weighting/oversampling is applied to the **training split only**.
- Outliers marked "keep" (rare but real tumors) are retained so the model sees the full size range.
