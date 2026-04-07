# Sanskrit-Polish Linguistic Analysis

**Can machine learning find what a language learner notices?**

I grew up studying Sanskrit in school. Its grammar is famously complex, built on a system of cases, declensions, and morphological rules that take years to internalize. When I moved to Poland and began learning Polish, something clicked immediately: the grammar felt like Sanskrit. The case system, the inflectional complexity, the way meaning is carried by word endings rather than word order, all of it reminded me strongly of Sanskrit.

This project is a computational test of that intuition. Using NLP and machine learning on aligned verse pairs from the Sanskrit *Pancatantra* and its Polish translation, I asked: **does the pipeline find the same structural kinship between these two languages that I found as a learner?**

The short answer: yes, but only when you look at the right signal.

## The Text

The [*Pancatantra*](https://en.wikipedia.org/wiki/Panchatantra) is one of the oldest collections of fables in the world, originally composed in Sanskrit. The text is linguistically rich and structurally regular (verse pairs with known alignment), which makes it useful for cross-lingual comparison.

## Methods

The analysis runs across five notebooks:

| Notebook | What it does |
|---|---|
| `sanskrit_polish_structural_similarity.ipynb` | Baseline structural and semantic comparison using embedding cosine similarity and length/structure features |
| `sanskrit_polish_morphology_enhanced.ipynb` | Sandhi-aware morphological complexity analysis; maps shared inflectional complexity between Sanskrit and Polish |
| `sanskrit_polish_cluster_interpretation.ipynb` | K-means and hierarchical agglomerative clustering to identify verse-pair typology |
| `sanskrit_polish_nn_error_analysis.ipynb` | Nearest-neighbor error analysis to find where and why the model fails |
| `sanskrit_polish_combined_dashboard.ipynb` | Summary dashboard combining all signals |

### Models and tools used

- Embeddings: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (SentenceTransformer)
- Linguistic parsing: `stanza` (Polish pipeline: tokenization, POS tagging, lemmatization, dependency parsing)
- Clustering: K-Means (`n_clusters=k`, `n_init=10`) and Hierarchical Agglomerative Clustering (Ward linkage)
- Similarity scoring: handcrafted structural and morphological complexity features combined with embedding cosine similarity

## Key Results

### Morphological complexity similarity is high

Using a shared sandhi-aware complexity space:

- `complexity_similarity` mean is about **0.916**
- `combined_morph_score` mean is about **0.649**

This supports the core hypothesis that these languages preserve inflectional complexity patterns across translation at a high rate.

### Semantic embedding similarity is moderate

- `embedding_cosine` mean is about **0.216**
- `combined_similarity` mean is about **0.414**

For cross-lingual literary translation, moderate embedding-level semantic overlap is expected.

### Clustering revealed interpretable verse-pair types

Four meaningful clusters emerged (sizes: 214, 155, 76, 17), including high-similarity groups, lower-similarity/divergent groups, and long/complex verse groups.

### NN error analysis identified breakdown regions

Lowest-similarity pairs concentrated around semantic drift, compressions/expansions, and structurally mismatched pairs.

## Main Finding

The two languages look far apart by semantic embeddings, but close by morphological complexity behavior.

The translation pair preserves grammatical and inflectional complexity patterns better than surface semantics alone suggests.

## Running the Notebooks

Install dependencies:

```bash
pip install -r requirements.txt
```

Quick start:

```bash
jupyter notebook
```

Run notebooks in order:

1. `sanskrit_polish_structural_similarity.ipynb`
2. `sanskrit_polish_morphology_enhanced.ipynb`
3. `sanskrit_polish_cluster_interpretation.ipynb`
4. `sanskrit_polish_nn_error_analysis.ipynb`
5. `sanskrit_polish_combined_dashboard.ipynb`

Inputs:

- `sanskrit.txt`
- `polish_translation.txt`

Main generated outputs:

- `verse_similarity_results.csv`
- `morphology_enhanced_scores.csv`
- `morphology_complexity_parity_report.csv`
- `cluster_interpretation_report.csv`
- `nn_error_analysis.csv`
- `combined_dashboard_report.csv`

## Data and Licensing Notes

- Sanskrit source text in this repository is based on GRETIL-provided material.
- Please keep source attribution and licensing information with downstream reuse.
- If you make the repository public, verify that all included text/translation assets are shareable under your intended repository license.

## Limitations

- Sanskrit morphology is handled with sandhi-aware heuristics, not a full Paninian-grade parser.
- Similarity metrics reflect the selected feature space and alignment quality.
- Results are strong for complexity patterns, but should be treated as computational evidence, not final linguistic proof.

## About

This is a personal project sitting at the intersection of childhood memory, language learning, and data science. It started with a table I drew in a notebook to help myself learn Polish declensions and turned into a question about whether NLP could find the same pattern.

Built by [Megha Mogarkar](https://github.com/mmogarkar).