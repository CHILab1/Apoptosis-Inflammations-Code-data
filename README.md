# Apoptosis & Inflammatory Pathways Dataset
Official repository for the work entitled "Biochemical characterization of bioaccessible fractions and insoluble fiber-bound polyphenols in Sicilian Opuntia ficus-indica (L.Mill) fruit: an integrated HPLC-QTOF-MS analysis with AI-driven bioactivity prediction"

## Overview
This repository provides a curated dataset of chemical compounds annotated for their involvement in **apoptotic** and **inflammatory pathways**.

Each compound is identified by its **ChEMBL ID** and **canonical SMILES representation**, and is associated with pathway-specific labels. The dataset is designed for use in **cheminformatics**, **computational biology**, and **machine learning applications** targeting biological pathway classification.

---

## Dataset Structure

The dataset is organized into two main directories:
Inflammations_labeled/
Apoptosis_labeled/


Each directory contains multiple `.csv` files. Every file represents a labeled subset of compounds associated with the respective biological pathway.

---

## File Format

Each CSV file includes the following columns:

- `ChEMBL_ID` → Unique identifier of the compound (from ChEMBL database)  
- `Canonical_SMILES` → Standardized molecular representation  
- `Label` → Assigned label indicating pathway relevance  

### Example
ChEMBL_ID,Canonical_SMILES,Label
CHEMBL25,CC(=O)OC1=CC=CC=C1C(=O)O,1
CHEMBL190,C1=CC=C(C=C1)O,0


---

## Labels

Labels are defined as:

- `1` → Compound associated with the pathway  
- `0` → Compound not associated with the pathway  

Each folder corresponds to a specific biological context:

- **Inflammations_labeled/** → compounds related to inflammatory processes  
- **Apoptosis_labeled/** → compounds related to apoptotic processes  

---

## Use Cases

This dataset can support:

- Binary classification of compounds by biological pathway  
- Molecular representation learning (SMILES-based models)  
- Drug discovery and pathway-specific screening  
- Benchmarking machine learning models  

---

## Getting Started

Clone the repository:

```bash
git clone https://github.com/CHILab1/Apoptosis-Inflammations-Code-data.git
```

## Citation
```

```


