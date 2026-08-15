# Information Retrieval

A comprehensive collection of implementations and assignments covering core concepts in Information Retrieval (Spring 2024, ISI Kolkata).

## Overview

This repository demonstrates practical implementations of fundamental and advanced IR techniques including:
- **Text Indexing & Search**: PyLucene-based indexing and retrieval systems
- **Ranking Models**: BM25, TF-IDF, and similarity measures
- **Dimensionality Reduction**: SVD for collaborative filtering and recommendation systems
- **Graph Analysis**: Co-authorship network analysis using PySpark
- **Evaluation Metrics**: Precision, recall, NDCG, and RMSE for IR evaluation

## Table of Contents

- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Key Modules](#key-modules)
- [Datasets](#datasets)
- [Results](#results)

## Project Structure

```
InformationRetrieval/
├── README.md                                    # This file
├── pylucene-indexer.py                          # PyLucene indexer for movie plots
├── pylucene-searcher.py                         # PyLucene search interface
├── pylucene-combined.ipynb                      # Complete PyLucene workflow with analysis
├── PySpark Tutorial.ipynb                       # PySpark RDD operations tutorial
├── SVD and Movie Ratings Prediction.ipynb       # SVD-based collaborative filtering
├── Evaluation.ipynb                             # IR evaluation metrics (precision, recall, NDCG)
├── Trump.txt                                    # Text corpus for PySpark examples
├── pylucene_samples/                            # Pre-existing PyLucene example implementations
│   ├── IndexFiles.py
│   ├── SearchFiles.py
│   ├── FacetExample.py
│   ├── PorterStemmerAnalyzer.py
│   └── ...
├── Basic Indexer (not using lucene)/            # Baseline IR system implementation
│   └── basic-indexer-retriever.ipynb            # Manual inverted index and retrieval
├── DBLP_CoAuthorship_Pyspark/                   # Graph analysis using PySpark
│   └── DBLP_CoAuthorship_Pyspark_CS2320.ipynb   # Co-authorship network analysis
└── .gitignore                                   # Git ignore patterns
```

## Requirements

- Python 3.8+
- Jupyter Notebook
- PyLucene (for advanced indexing/search)
- PySpark (for distributed graph processing)
- NumPy, Pandas, SciPy (for numerical computing)
- NLTK (for NLP operations)

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/sharanya-dasgupta001/InformationRetrieval.git
   cd InformationRetrieval
   ```

2. **Install Python dependencies**
   ```bash
   pip install numpy pandas scipy scikit-learn nltk matplotlib pandas
   ```

3. **Optional: Install PyLucene** (for advanced indexing)
   ```bash
   pip install PyLucene
   ```

4. **Optional: Install PySpark** (for distributed processing)
   ```bash
   pip install pyspark
   ```

5. **Start Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## Usage

### Basic Inverted Index & Retrieval
Start with the basic implementation to understand core IR concepts:
```
Basic Indexer (not using lucene)/basic-indexer-retriever.ipynb
```
- Build an inverted index from movie plots
- Implement word tokenization and stemming
- Perform basic keyword search and ranking

### PyLucene Indexing & Search
For production-grade full-text search:
```bash
python pylucene-indexer.py      # Build index
python pylucene-searcher.py     # Search interface
```
Or use the combined notebook:
```
pylucene-combined.ipynb
```

### Movie Rating Prediction (SVD)
Analyze collaborative filtering with singular value decomposition:
```
SVD and Movie Ratings Prediction.ipynb
```
- Automatically downloads MovieLens small dataset
- Compares naive averaging vs SVD-based predictions
- Evaluates performance using RMSE

### IR Evaluation Metrics
Understand and implement evaluation techniques:
```
Evaluation.ipynb
```
- Precision, Recall, and F1-score
- Normalized Discounted Cumulative Gain (NDCG)
- Mean Reciprocal Rank (MRR)

### PySpark Tutorials
Learn distributed computing concepts:
```
PySpark Tutorial.ipynb              # RDD operations and word count
DBLP_CoAuthorship_Pyspark/          # Graph analysis on DBLP network
```

## Key Modules

### 1. Text Indexing (`pylucene-indexer.py`)
- Uses Apache Lucene for efficient full-text indexing
- Supports English analyzer with stemming
- Stores document title and plot for retrieval

### 2. Search Engine (`pylucene-searcher.py`)
- Implements BM25 similarity ranking
- Supports complex query parsing
- Returns ranked results with relevance scores

### 3. Basic IR System
- Manual inverted index construction
- TF-IDF ranking without external libraries
- Useful for understanding IR fundamentals

### 4. Collaborative Filtering (SVD)
- Matrix decomposition for implicit feedback
- Handles sparse user-item ratings
- Predicts missing ratings and ranks items

### 5. Graph Analysis (PySpark)
- Analyzes co-authorship networks
- Computes graph metrics (degree, clustering)
- Distributed processing for scalability

## Datasets

The repository automatically downloads datasets from public sources:

| Dataset | Source | Size | Usage |
|---------|--------|------|-------|
| Movie Plots | [GitHub](https://github.com/kiq005/movie-recommendation) | ~77 MB | Movie plot indexing & search |
| MovieLens Small | [GroupLens](https://files.grouplens.org/datasets/movielens/) | ~50 MB | Rating prediction & collaborative filtering |
| DBLP Co-authorship | [Stanford SNAP](https://snap.stanford.edu/data/com-DBLP.html) | ~13 MB | Graph analysis & network metrics |
| Trump Speeches | Local corpus | 0.88 MB | PySpark RDD operations tutorial |

**Note**: All datasets are downloaded automatically on first run. They are listed in `.gitignore` to keep the repository lightweight.

## Results

### Search System Evaluation
- **Index Construction**: ~2-3 seconds for 34K+ movie plots
- **Query Performance**: <100ms average query time
- **BM25 Ranking**: Adjustable parameters (k1=1.8, b=0.3)

### Movie Rating Prediction (RMSE)
| Method | RMSE |
|--------|------|
| Naive (Average rating) | ~1.45 |
| SVD (k=5) | ~1.35 |
| SVD (k=10) | ~1.20 |
| SVD (k=20) | ~1.10 |

### Graph Analysis (DBLP)
- **Nodes**: ~317K authors
- **Edges**: ~1.05M co-authorship connections
- **Average Degree**: ~6.6

## Learning Outcomes

Upon completion, you will understand:
1. How to build and query full-text search indices
2. Core ranking algorithms (TF-IDF, BM25)
3. Evaluation metrics for IR systems
4. Dimensionality reduction for recommendation
5. Distributed processing with PySpark
6. Graph analysis techniques

## Notes

- All notebooks use **relative paths** for cross-platform compatibility
- Code is tested on Windows, macOS, and Linux
- Datasets are automatically downloaded on first execution
- Some notebooks require Java runtime for PyLucene

## References

- Majumdar, D. (Spring 2024). Information Retrieval. ISI Kolkata.
- [Apache Lucene Documentation](https://lucene.apache.org/)
- [MovieLens Dataset](https://grouplens.org/datasets/movielens/)
- [Stanford SNAP Datasets](https://snap.stanford.edu/)

## License

Educational use - ISI Kolkata Course Materials (Spring 2024)
