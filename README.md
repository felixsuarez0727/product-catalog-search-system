# Product Catalog Search System

A Python-based search and data-cleaning pipeline for laboratory and scientific product catalogs. It helps you turn messy supplier data into a normalized, deduplicated, and searchable catalog that supports both exact SKU lookup and semantic product search.

## Table of contents

- [Why this project matters](#why-this-project-matters)
- [What you can do with it](#what-you-can-do-with-it)
- [Quick demo](#quick-demo)
- [Quick start](#quick-start)
- [How the project works](#how-the-project-works)
- [Search behavior](#search-behavior)
- [Tech stack](#tech-stack)
- [CLI workflow](#cli-workflow)
- [Example searches](#example-searches)
- [Search results](#search-results)
- [Running tests](#running-tests)
- [Notes](#notes)
- [Future improvements](#future-improvements)

## Why this project matters

Catalogs are often inconsistent:

- product names vary in writing style
- duplicate entries appear under slightly different SKUs or labels
- supplier HTML pages and CSV exports do not match cleanly
- searching by natural language is harder than searching by exact model number

This project solves that by combining:

- normalization and deduplication
- supplier snapshot parsing
- metadata merging
- exact catalog-number matching
- semantic search using embeddings

---

## What you can do with it

- normalize raw catalog data
- detect and merge duplicate records
- merge CSV catalog data with a manufacturer HTML snapshot
- search by exact SKU or by natural language
- filter results by manufacturer or category
- build a reusable product search index from the cleaned dataset

---

## Quick demo

The project ships with an interactive CLI. The flow is intentionally simple: first build the index, then search, then optionally filter by manufacturer and category.

### Step 1: Build the search index

```text
$ python main.py

============================================================
Product Catalog Build and Search
============================================================
1. Build search index
2. Search products
3. Exit

Select an option (number): 1

Search index successfully built.
```

This step runs the full preprocessing pipeline: normalization, duplicate resolution, snapshot merge, and embedding generation.

### Step 2: Search by concept

```text
============================================================
Hybrid Product Search
============================================================
Type 'back' to return to the main menu.

Search: PCR reagents
Manufacturer (optional):
Category (optional):
```

The user can search by natural language instead of only by exact catalog number. The system ranks the most relevant matches using semantic similarity.

### Step 3: Filter and inspect results

```text
Found 5 result(s)

------------------------------------------------------------
#1
SKU          : CH-10160
Name         : PCR Master Mix
Manufacturer : Novagen
Category     : Molecular Biology
Score        : 0.923
Reason       : High semantic similarity.
```

This final step shows the ranked results, including the score and explanation for each match. A user can also narrow the results with manufacturer and category filters.

---

## Quick start

### Prerequisites

- Python 3.9–3.13
- Git

> The project has been tested with Python 3.12.

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

> On Windows, the first install of `sentence-transformers` may fail because of path-length issues. If that happens, rerun the same command or clone the project into a shorter path such as `C:\dev\project`.

### 5. Run the app

```bash
python main.py
```

---

## How the project works

```text
Catalog CSV
     │
     ▼
Normalize fields
     │
     ▼
Detect duplicate / near-duplicate SKUs
     │
     ▼
Validate product name similarity
     │
     ▼
Merge confirmed duplicates
     │
     ▼
Parse manufacturer HTML snapshot
     │
     ▼
Merge both data sources
     │
     ▼
Generate semantic embeddings
     │
     ▼
Search by SKU or natural language
```

### Core processing steps

1. Catalog normalization
   - standardizes names and identifiers
   - fills missing values where possible
   - reduces inconsistencies across rows

2. Duplicate resolution
   - groups products by catalog number
   - preserves the richest information
   - keeps the lowest available price
   - logs conflicting values for review

3. Snapshot merge
   - matches supplier HTML records with the normalized catalog
   - supports exact and fuzzy SKU matching
   - keeps catalog-only or snapshot-only results separated

4. Semantic search
   - converts queries to embeddings with `sentence-transformers/all-MiniLM-L6-v2`
   - compares them against product embeddings using cosine similarity
   - returns the best matches with relevance scores

---

## Search behavior

The system supports two search modes:

### 1. Exact SKU lookup

If the user types a catalog number such as:

```text
CH-10160
```

it is matched directly against the product catalog and returned immediately.

### 2. Semantic query search

If the query is not an exact SKU, the system creates a vector embedding and compares it to the catalog embeddings. The result is a ranked list of the most relevant products, optionally filtered by manufacturer or category.

---

## Tech stack

The project is built with Python 3.12 and uses:

- **BeautifulSoup** – parses the HTML snapshot and extracts structured product information
- **RapidFuzz** – performs fuzzy SKU matching for minor formatting errors
- **Sentence Transformers** – generates embeddings for product records and search queries
- **scikit-learn** – calculates cosine similarity for ranked search results
- **NumPy** – handles efficient numeric operations behind the search workflow

---

## CLI workflow

### Build search index

Option 1 runs the full preprocessing pipeline:

- normalizes the catalog
- detects and merges duplicate products
- parses the manufacturer HTML snapshot
- merges the two data sources
- generates semantic embeddings
- builds the searchable index

### Search products

Option 2 lets the user search by:

- catalog number (SKU)
- natural language query
- manufacturer filter
- category filter

Example:

```text
Search: PCR reagents
Manufacturer (optional): Novagen
Category (optional): Molecular Biology
```

To return to the main menu:

```text
Search: back
```

---

## Example Searches

### Exact SKU search

```text
Search: CH-10160
```

Returns the exact matching product.

---

### Semantic search

```text
Search: DNA extraction kit
```

or

```text
Search: pH-metr stolowy
```

or

```text
Search: Laboratory plasticware
```

or

```text
Search: Master Mix do RT-PCR
```

---

### Search with manufacturer filter

```text
Search: PCR reagents
Manufacturer (optional): MedioScience
Category (optional):
```

Only products manufactured by **MedioScience** are returned.

---

### Search with category filter

```text
Search: laboratory
Manufacturer (optional):
Category (optional): laboratory plasticware
```

Only products belonging to the selected category are returned (None in this case).

---

### Search with both filters

```text
Search: Plytki 96-dolkowe
Manufacturer (optional): MedioScience
Category (optional): laboratory plasticware
```

Only products matching the semantic query and both filters are returned.

---

## Search Results

Each search result includes:

- SKU
- Product name (Polish)
- Manufacturer
- Category
- Relevance score
- Explanation of the match

---

## Running Tests

The project includes a test suite covering the main scenarios described in the assignment, including catalog normalization, duplicate and near-duplicate detection, HTML parsing, data merging, typo handling, hybrid search, and relevance scoring.

Install `pytest` and run the complete test suite:

```bash
pip install pytest
pytest -v
```

### Optional: Validate Similarity Thresholds

To reproduce the empirical validation of the SKU and name similarity thresholds on the complete catalog, run:

```bash
python validate_threshold.py data/katalog_probka.csv
```

This utility analyzes the catalog and reports how the selected similarity thresholds behave across all product pairs, providing additional evidence that the chosen values correctly distinguish true duplicate/typo cases from unrelated products with similar catalog numbers.

---

## Notes

- **Product categories were normalized to a consistent English vocabulary** to improve filtering and semantic search.

- **Product names were intentionally preserved in their original language (Polish)** to avoid modifying the source data. The search index therefore operates on the original product names together with the normalized categories, manufacturer information, and any additional product details.

- The assignment suggests `FAISS` as a possible vector search backend. For this implementation, `scikit-learn` was chosen due to compatibility considerations and because the dataset is relatively small, where brute-force cosine similarity is sufficiently efficient. If the catalog were to grow significantly or support a high volume of concurrent similarity queries, a dedicated vector index such as `FAISS` would be the preferred solution.

---

## Future Improvements
To improve multilingual retrieval, the embedding model could be replaced with a multilingual Sentence Transformer (e.g., `paraphrase-multilingual-MiniLM-L12-v2`) or product names or additional attributes could be translated during the normalization stage before generating embeddings.