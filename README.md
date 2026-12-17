# Antibiotic QSAR, Pharmacophore Modelling, and Molecular Design

**Author:** Bakhtawar Tasawar  
**Degree:** MPhil Bioinformatics  
**Institution:** Quaid-i-Azam University, Islamabad  

## Overview

This repository organizes the computational workflow for an MPhil Bioinformatics research project studying 44 antibiotics mapped to 13 distinct Protein Data Bank (PDB) structure identifiers (with Penicillin-Binding Protein [PBP] complex features analyzed in the downstream feature workbooks). The workflow spans structure collection, unsupervised clustering of docking/molecular dynamics (MD) features, 2D/3D molecular descriptor generation, QSAR regression and classification with leave-one-out cross-validation (LOOCV), pharmacophore consensus profiling, genetic-algorithm-based molecular design, and candidate activity prediction.

---

## Reproducibility and Current Limitations

> **Important:** This repository currently contains **code and documentation only**. No input datasets, external Excel/CSV tables, downloaded structures, PaDEL-Descriptor binaries, or pre-trained model artifacts are included.

### Key Limitations to Know Before Running
- **Archived vs. Modular Notebooks:**
  - [archive/bakhtawar_bs_antibiotic_updated_LOOCV (1).ipynb](archive/bakhtawar_bs_antibiotic_updated_LOOCV%20(1).ipynb) (and the identical root copy) is the original, end-to-end Google Colab notebook containing **58 saved outputs** as an archival record.
  - [notebooks/01_Data_Collection.ipynb](notebooks/01_Data_Collection.ipynb) through [notebooks/08_QSAR_Prediction_and_Candidate_Evaluation.ipynb](notebooks/08_QSAR_Prediction_and_Candidate_Evaluation.ipynb) are modular extracts without saved outputs. Some steps from the original workflow (ChEMBL `IC50`/`pIC50` retrieval and merging into `QSAR_input.csv`) and external scripts (`Clustering_script.ipynb`, generation of `pharmacophore_with_sdf_names.csv` and `novel_descriptors.csv`) are not self-contained in `notebooks/01`–`08`.
- **Working Directory vs. Portfolio Folders:** Notebooks `01`–`08` currently read and write files relative to the **execution working directory** (e.g., `./ligands_sdf/`, `./QSAR_input.csv`, `./models/`, `./clustering_outputs/`) rather than consistently reading from `data/` or writing to `results/`. The `data/` and `results/` folders are currently organizational placeholders.
- **Notebook-Specific Execution Blockers:**
  - **`01_Data_Collection.ipynb`:** Can run standalone with internet access (PubChem and RCSB PDB), though it has no timeout/retry handling.
  - **`02_PCA_and_Clustering.ipynb`:** Requires external `AB_features_PBPs.xlsx` (not included) and does **not** export `clustering_outputs/Antibiotic_Cluster_Assignments.csv` needed by `06`.
  - **`03_Molecular_Descriptors_and_Feature_Analysis.ipynb`:** Requires `ligands_sdf/` from `01` plus Java and `PaDEL-Descriptor/PaDEL-Descriptor.jar` (not included). Does not fetch `pIC50` or build `QSAR_input.csv`.
  - **`04_QSAR_Modelling_and_Regression.ipynb`:** Requires `QSAR_input.csv` (generated only in the archival notebook, not in `01`–`03`). Standardizes features before train/test split and cross-validation.
  - **`05_QSAR_Classification_and_Model_Evaluation.ipynb`:** Cannot run independently—relies on in-memory variables from `04` (`X_scaled`, `y`, `X_clean`, `df`, `scaler`) rather than loading `QSAR_input.csv`, and its calibration cell references an undefined `X_full_res_topk` variable. Also evaluates permutation importance on the full `X_scaled` matrix using misaligned column names (`df.drop(columns=['pIC50']).columns`).
  - **`06_Pharmacophore_Modelling.ipynb`:** Requires `clustering_outputs/Antibiotic_Cluster_Assignments.csv` (from the archival notebook, not `02`) and `ligands_sdf/`. Cell 6 calls `plt` without importing `matplotlib.pyplot`.
  - **`07_Genetic_Algorithm_Based_Molecular_Design.ipynb`:** Contains two GA blocks: the first block (Cell 4) references `fdef` and `cosine` before they are defined in Cell 10; the second block uses a hardcoded 5-feature consensus vector (`[4.4, 6.33, 1.27, 1.27, 1.13]`) instead of the values loaded from `Pharmacophore_Consensus.csv`, and requires Java + `PaDEL-Descriptor/PaDEL-Descriptor.jar`. Cell 1 also includes `!pip install -q rdkit-pypi`.
  - **`08_QSAR_Prediction_and_Candidate_Evaluation.ipynb`:** Requires `QSAR_input.csv`, `RandomForest_QSAR_model.pkl` (`04`), `models/*` (`05`), external `novel_descriptors.csv` (note: `07` outputs `novel_compounds_descriptors.csv`, not `novel_descriptors.csv`), and external `pharmacophore_with_sdf_names.csv`. Both regression and classification sections overwrite `Name_with_pIC50.csv`, 18 missing training features are zero-filled before prediction, and the `decision_function` fallback imports `MinMaxScaler` from `sklearn.metrics` instead of `sklearn.preprocessing`.

---

## Repository Structure

```text
├── README.md
├── .gitignore
├── requirements.txt
├── environment.yml
├── bakhtawar_bs_antibiotic_updated_LOOCV (1).ipynb   # Original comprehensive notebook (preserved)
├── archive/
│   └── bakhtawar_bs_antibiotic_updated_LOOCV (1).ipynb   # Byte-for-byte archival copy
├── notebooks/
│   ├── 01_Data_Collection.ipynb
│   ├── 02_PCA_and_Clustering.ipynb
│   ├── 03_Molecular_Descriptors_and_Feature_Analysis.ipynb
│   ├── 04_QSAR_Modelling_and_Regression.ipynb
│   ├── 05_QSAR_Classification_and_Model_Evaluation.ipynb
│   ├── 06_Pharmacophore_Modelling.ipynb
│   ├── 07_Genetic_Algorithm_Based_Molecular_Design.ipynb
│   └── 08_QSAR_Prediction_and_Candidate_Evaluation.ipynb
├── data/
│   ├── README.md
│   ├── raw/
│   ├── processed/
│   └── external/
├── models/
└── results/
    ├── clustering/
    ├── qsar/
    ├── pharmacophore/
    └── candidates/
```

---

## Workflow Stages (`notebooks/`)

1. **`01_Data_Collection.ipynb`** — Downloads 3D ligand structures (`.sdf`) from PubChem and target structures (`.pdb`) from RCSB PDB for 44 antibiotics mapped to 13 distinct PDB IDs.
2. **`02_PCA_and_Clustering.ipynb`** — Compares six clustering approaches (KMeans, Agglomerative, GMM, Spectral, Birch, and UMAP + KMeans) on PCA projections of 11 docking/MD features from `AB_features_PBPs.xlsx` (adapted from `Clustering_script.ipynb`).
3. **`03_Molecular_Descriptors_and_Feature_Analysis.ipynb`** — Converts ligand `.sdf` files to SMILES (`ligands_smiles.csv`), computes 2D/3D descriptors and fingerprints via PaDEL-Descriptor (`-2d -3d -fingerprints`), and maps PubChem CIDs to compound names (`padel_descriptors_named.csv`).
4. **`04_QSAR_Modelling_and_Regression.ipynb`** — Trains and evaluates Random Forest, XGBoost, and SVR regressors on `QSAR_input.csv` (`pIC50`) using a 60/40 train–test split, 10-fold CV, LOOCV, and 100-iteration SVR Y-randomization.
5. **`05_QSAR_Classification_and_Model_Evaluation.ipynb`** — Evaluates Random Forest, XGBoost, and SVM classifiers under LOOCV at `pIC50 >= 6.0` and balanced `pIC50 >= 4.57` (`RandomOverSampler`), performs precision–recall and F1/MCC threshold sweeps, computes permutation importances, exports model artifacts and a soft-voting ensemble to `models/`, and includes an incomplete `CalibratedClassifierCV` section referencing `X_full_res_topk`.
6. **`06_Pharmacophore_Modelling.ipynb`** — Extracts RDKit `BaseFeatures.fdef` pharmacophore feature counts for selected clusters (`[0, 1]`) and computes the consensus profile (`Pharmacophore_Consensus.csv` / `.json`).
7. **`07_Genetic_Algorithm_Based_Molecular_Design.ipynb`** — Evolves candidate SMILES strings via character-level mutation/crossover scored by cosine similarity to a consensus pharmacophore vector, then runs PaDEL 2D and fingerprint descriptor generation (`-2d -fingerprints`) to produce `novel_compounds_descriptors.csv`.
8. **`08_QSAR_Prediction_and_Candidate_Evaluation.ipynb`** — Applies the saved regression and classification models to `novel_descriptors.csv` and merges predictions with `pharmacophore_with_sdf_names.csv`.

---

## Environment Setup

The original analysis ran in Google Colab (archival outputs show Python 3.11, `rdkit==2025.3.5`, and `numpy==2.0.2`). Exact reproducibility of the environment is not guaranteed because most package versions in the original Colab session were unpinned.

### Conda (Recommended)
```bash
conda env create -f environment.yml
conda activate mphil-antibiotic-qsar
```

### pip (Python 3.11)
```bash
pip install -r requirements.txt
```

Both `environment.yml` and `requirements.txt` include `jupyter` and `ipykernel` so you can launch and execute notebooks locally:
```bash
jupyter notebook
```

### External Non-Python Prerequisites
- **Java Runtime Environment (JRE/JDK)** and **`PaDEL-Descriptor/PaDEL-Descriptor.jar`** placed relative to the notebook execution directory (required by notebooks `03` and `07`).
- **Execution Directory Note:** Because notebooks `01`–`08` use relative paths in the current working directory, run them from a shared working directory containing the required inputs unless paths are refactored.
