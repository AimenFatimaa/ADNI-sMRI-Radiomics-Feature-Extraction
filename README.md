# ADNI sMRI Radiomic Feature Extraction

## Overview

This repository presents a radiomics-based feature extraction pipeline for T1-weighted structural Magnetic Resonance Imaging (sMRI) data from the Alzheimer's Disease Neuroimaging Initiative (ADNI).

The implementation uses PyRadiomics to extract quantitative features from preprocessed MRI scans using corresponding gray matter (GM) segmentation masks. It includes first-order statistical, texture, and 3D shape features to characterize the structural properties of brain tissue.

The current implementation has been applied to the **stable Mild Cognitive Impairment (sMCI) group**, with the code designed to be adaptable to other diagnostic groups and compatible structural MRI datasets.

## Objective

The objective is to extract quantitative radiomic features from structural MRI scans to support subsequent analysis and machine learning-based classification tasks related to Alzheimer's disease.

## Dataset

The MRI data used in this implementation were obtained from the Alzheimer's Disease Neuroimaging Initiative (ADNI).

- **Imaging modality:** T1-weighted structural MRI (sMRI)
- **Current implementation:** Stable Mild Cognitive Impairment (sMCI)
- **Number of MRI scans processed:** 474
- **Segmentation:** Corresponding gray matter (GM) masks
- **Input format:** NIfTI (`.nii` / `.nii.gz`)

The MRI scans were preprocessed before feature extraction. Each MRI scan was paired with its corresponding GM segmentation mask.

The ADNI dataset is not included in this repository. Access to ADNI data is subject to its data-sharing and usage policies.

## Methodology

### 1. Input MRI and GM Masks

The pipeline takes two inputs:

- Preprocessed T1-weighted structural MRI scans.
- Corresponding gray matter segmentation masks.

MRI scans and their masks are matched using subject identifiers. The image-mask pairs must have compatible spatial geometry.

### 2. Radiomic Feature Extraction

PyRadiomics is used to extract features from the MRI scans using the corresponding GM masks.

Two image types are configured:

- **Original:** Features extracted from the original MRI image.
- **LoG (Laplacian of Gaussian):** Features extracted after applying LoG filtering with sigma values of 1.0 and 2.0.

The following feature classes are enabled:

| Feature Class | Description |
|---|---|
| First Order | Statistical properties of image intensity values |
| GLCM | Gray Level Co-occurrence Matrix texture features |
| GLRLM | Gray Level Run Length Matrix features |
| GLSZM | Gray Level Size Zone Matrix features |
| GLDM | Gray Level Dependence Matrix features |
| NGTDM | Neighbouring Gray Tone Difference Matrix features |
| Shape | Three-dimensional shape characteristics |

### 3. Batch Processing and Checkpointing

To handle multiple MRI scans efficiently, the implementation uses batch processing and checkpoint-based saving.

- MRI scans are processed in batches.
- Joblib parallel processing is used.
- Extracted features are periodically saved to a CSV file.
- Previously processed subject entries are skipped when resuming an interrupted extraction process.
- Diagnostic metadata are excluded from the final feature output.

### 4. Output Generation

The extracted radiomic features are organized into a tabular dataset, where each row represents an MRI scan and the columns contain the corresponding extracted features.

The current extraction produced an output dataset with **474 rows and 293 columns**, including the subject index and extracted feature columns. 474 subjects and 293 radiomic features extracted.

The complete participant-level feature dataset is not included in this repository.

## Repository Structure

```text
ADNI-sMRI-Radiomics-Feature-Extraction/
│
├── README.md
├── sMCI_radiomics_extraction.ipynb
│
└── sample_output/
    └── sample_radiomic_features.xlsx
```

## Sample Output

A small sample of the extracted radiomic features is provided in the `sample_output` directory.

The Excel file contains selected feature columns and a limited number of anonymized sample rows to demonstrate the structure and format of the extraction output.

It is provided for demonstration purposes and does not represent the complete feature dataset.

## Requirements

The main dependencies include:

- Python
- PyRadiomics
- SimpleITK
- NumPy
- Pandas
- Joblib

## Adaptability

Although the current implementation has been demonstrated on the sMCI group, the extraction pipeline can be adapted to other diagnostic groups, including cognitively normal (CN), Alzheimer's disease (AD), and progressive mild cognitive impairment (pMCI).

To apply the pipeline to another group or compatible structural MRI dataset, the input directories and corresponding image-mask pairs need to be updated.

## Data Availability

This repository contains the feature extraction implementation and a small sample of the output.

It does not distribute:
- Raw ADNI MRI scans.
- Preprocessed participant-level MRI volumes.
- Gray matter segmentation masks.
- The complete participant-level radiomic feature dataset.
Researchers must obtain the imaging data through the appropriate data-access procedures.

## Reference
J. J. Van Griethuysen, A. Fedorov, C. Parmar, A. Hosny, N. Aucoin, V. Narayan, R. G. Beets-Tan, J.-C. Fillion-Robin, S. Pieper, and H. J. Aerts, “Computational radiomics system to decode the radiographic phenotype,” Cancer research, vol. 77, no. 21, pp. e104–e107, 2017.

## Disclaimer

This repository is intended for academic and research purposes. The extracted radiomic features are quantitative imaging measurements and should not be interpreted as clinical diagnoses or independently validated biomarkers.
