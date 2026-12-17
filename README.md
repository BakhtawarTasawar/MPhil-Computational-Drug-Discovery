# Dynamic Characterization Study of FDA-Approved Antibiotics Targeting Cell Wall Proteins

**Bakhtawar Tasawar**  
MPhil Bioinformatics · Quaid-i-Azam University, Islamabad, Pakistan  
[GitHub repository](https://github.com/BakhtawarTasawar/MPhil-Computational-Drug-Discovery)

## Research overview

My MPhil research examined 44 β-lactam antibiotics in complex with bacterial penicillin-binding proteins (PBPs), which participate in cell-wall synthesis. I investigated how the complexes differed in structural dynamics, which chemical features recurred in selected groups and whether computational models could estimate recorded activity.

I performed molecular docking with GOLD and ran 100 ns of GPU-accelerated molecular dynamics per complex using AMBER23 on Linux, totalling **4.4 μs**. I wrote Bash scripts for simulation setup and execution and CPPTRAJ scripts to analyse RMSD, RMSF, radius of gyration and B-factors. I also used MM/GBSA and MM/PBSA to estimate binding energies. These calculations provide computational estimates and do not constitute experimental measurements of binding affinity.

In the original study, I used a genetic algorithm for molecular design, support vector machine (SVM) screening and SwissADME property assessment to propose six β-lactam derivatives (Compound 1–6) for further evaluation.

## Findings from the study data

- **Structural variation.** The first two principal components explained **74.71%** of the total variance (PC1 54.62%, PC2 20.09%), capturing structural and energetic variation among antibiotic–PBP complexes.

- **Activity estimation.** Random Forest, XGBoost and Support Vector Regression (SVR) were compared using cross-validation to assess the relationship between molecular descriptors and biological activity on the pIC₅₀ scale.
## Notebook guide

The eight notebooks document downstream analysis. Docking, simulation, trajectory processing and SwissADME assessment took place outside this collection. The table describes code-reviewed workflows. The reviewed copies contain no saved execution outputs.

| Notebook | Analysis | Requirements and status |
|---|---|---|
| **01 · Data collection** | Maps 44 antibiotic names to 13 distinct PDB entries and requests structures from PubChem and RCSB PDB. | Requires internet access. The mapping does not establish that each PDB entry contains its paired antibiotic. |
| **02 · PCA and clustering** | Compares K-means, agglomerative clustering, Gaussian mixtures, spectral clustering, BIRCH and UMAP followed by K-means. | Requires the private workbook. Requires selection of a clustering method and verification of compound identities before exporting cluster assignments. |
| **03 · Molecular descriptors** | Converts ligand structures to SMILES and requests 2D and 3D descriptors and fingerprints from PaDEL. | Requires ligand SDF files, Java and PaDEL. Unmatched identifiers can be dropped. The QSAR training table is prepared separately. |
| **04 · QSAR regression** | Compares support vector regression, random forest and XGBoost using a holdout, ten-fold and leave-one-out evaluation, plus response randomisation for SVR. | Requires the private training table. No fitted pipelines are distributed. |
| **05 · QSAR classification** | Compares SVM, random forest and XGBoost using leave-one-out predictions, precision–recall analysis and nested model and threshold selection. | Requires the training table. Class counts determine whether nested evaluation and calibration are feasible. |
| **06 · Chemical feature profiles** | Counts RDKit feature families and calculates their mean counts per included compound. | Requires cluster assignments from 02, a selected cluster subset and matching SDF files. |
| **07 · Genetic algorithm-based molecular design** | Generates candidate molecules using graph-based mutation and crossover, with fitness evaluated through cosine similarity to the consensus chemical feature profile. | Requires the consensus profile from Notebook 06. PaDEL descriptor generation is optional. |
| **08 · Candidate evaluation** | Checks candidate identifiers, SMILES, structure audits and model schemas. | Includes local candidate-structure checks. |

## Workflow and interpretation

**Clustering.** Notebook 02 requests three clusters for comparison (`SELECTED_METHOD = None` by default). UMAP + K-means fits clusters in the embedding. All six silhouette scores use the same 11 standardised features. Four workbook names differ from the structure mapping and require identity checks before exporting `clustering_outputs/Antibiotic_Cluster_Assignments.csv` for Notebook 06.

**Quantitative structure–activity relationships (QSAR).** Notebooks 04 and 05 explore regression and classification approaches for activity prediction using Random Forest, XGBoost and SVM. The workflow incorporates fold-specific preprocessing, cross-validation, class imbalance handling and comparative model evaluation using two pIC₅₀ classification thresholds (6.0 and 4.57).

**Candidate evaluation.** Candidate molecules are assessed using chemical feature similarity and molecular descriptors. Notebook 08 supports candidate identity verification and checks descriptor compatibility with trained QSAR pipelines. Activity prediction requires compatible model inputs and fitted pipelines. The proposed compounds remain computational candidates for further experimental evaluation.

## Setup and data availability

Use a fresh Jupyter kernel with the repository root as the working directory. The Python analyses use NumPy, pandas, SciPy, scikit-learn, imbalanced-learn, XGBoost, RDKit, umap-learn, Matplotlib, seaborn, adjustText, openpyxl, Requests and joblib. PaDEL additionally requires Java and the PaDEL distribution at `PaDEL-Descriptor/PaDEL-Descriptor.jar`.

The public repository excludes `AB_features_PBPs.xlsx`, `QSAR_input.csv`, downloaded structures, trajectories, intermediate tables and fitted models. These dependencies prevent a complete rerun from the public files alone.
