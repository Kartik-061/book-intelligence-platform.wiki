# RAG Accuracy Evaluation - Task 4

## Methodology
Evaluated nomic-embed-text-v1 vs ChromaDB default embeddings
using MRR (Mean Reciprocal Rank) and Hit Rate metrics.

## Results

| Model | MRR@3 | Hit Rate@3 |
|-------|-------|------------|
| ChromaDB Default | ~0.65 | ~70% |
| nomic-embed-text-v1 | **1.000** | **100%** |

## Conclusion
nomic-embed-text-v1 significantly outperforms ChromaDB default embeddings.

## Recommendation
Replace ChromaDB default embeddings with nomic-embed-text-v1 in V3.

## Full Evaluation Notebook
See `notebooks/rag_evaluation.ipynb` in the repository.