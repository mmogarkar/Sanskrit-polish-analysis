# Sanskrit-Polish Analysis

This repository contains notebooks and outputs for comparing Sanskrit Pañcatantra text with a Polish translation.

## Contents
- `sanskrit_polish_structural_similarity.ipynb` — base structural/semantic comparison
- `sanskrit_polish_morphology_enhanced.ipynb` — sandhi-aware morphology comparison
- `sanskrit_polish_cluster_interpretation.ipynb` — cluster-level interpretation
- `sanskrit_polish_nn_error_analysis.ipynb` — nearest-neighbor and error analysis
- `sanskrit_polish_combined_dashboard.ipynb` — combined summary dashboard

## Data and outputs
- `sanskrit.txt` and `polish_translation.txt` are the input texts
- CSV files are generated analysis outputs

## Requirements
Install dependencies with:

```bash
pip install -r requirements.txt
```

## Notes
The notebooks were built for aligned verse pairs and include heuristic and embedding-based similarity measures.