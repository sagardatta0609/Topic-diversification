
# Topic-Diversification Recommendation System

### (LDA + MMR + Topic-Quota Based Re-ranking)

This project demonstrates a **content-based news recommendation system** enhanced with **diversification techniques** to reduce redundancy and improve recommendation variety.

It combines:

* **LDA (Latent Dirichlet Allocation)** for topic modeling
* **Cosine Similarity** for relevance scoring
* **MMR (Maximal Marginal Relevance)** for diversification
* **Topic-Quota Selection** for topic-balanced recommendations


## Objective

Traditional recommender systems often recommend highly similar items, leading to:

* Redundant recommendations
* Filter bubbles
* Poor content diversity

This project solves that by introducing **topic-aware diversification strategies** while maintaining relevance.


## System Pipeline

### 1️⃣ Data Loading

* Accepts CSV with columns: `id`, `title`, `content`
* Includes a built-in toy dataset for demonstration

### 2️⃣ Text Vectorization

* Uses `CountVectorizer`
* Removes English stopwords
* Converts text into document-term matrix

### 3️⃣ Topic Modeling (LDA)

* Learns latent topics from news content
* Produces:

  * Topic-word distributions
  * Document-topic distributions

### 4️⃣ User Simulation

* Simulates user interactions
* Generates:

  * Liked items
  * Ground-truth relevant items

### 5️⃣ Recommendation Strategies

#### Baseline (Pure Relevance)

Ranks documents using cosine similarity between:

```
User Profile ↔ Document Topic Vector
```

#### MMR (Maximal Marginal Relevance)

Balances:

```
Relevance - Redundancy
```

Formula:

```
Score = λ * Relevance - (1-λ) * Similarity_with_selected
```

#### Topic-Quota Method

* Ensures recommendations come from multiple dominant topics
* Prevents over-concentration in one topic

---

## Evaluation Metrics

The system evaluates each recommender using:

* **Precision@K**
* **Recall@K**
* **Intra-List Diversity**

Diversity is calculated as:

```
1 - Average Pairwise Similarity
```

Higher diversity = more varied recommendations

---

## Output Example

The script prints:

* Learned LDA topics
* Per-user evaluation table
* Aggregated mean metrics

Example:

```
Per-user evaluation:
user  baseline_precision  mmr_precision  tq_precision  ...

Aggregated (mean) metrics:
baseline_precision  0.20
mmr_precision       0.18
tq_precision        0.19
...
```

---

## Tech Stack

* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib (optional for visualization)

---

## Installation

```bash
pip install numpy pandas scikit-learn matplotlib
```

---

## How to Run

Simply execute:

```bash
python topic_diversification.py
```

Or run inside Jupyter Notebook.

---

## Project Structure

```
Topic-Diversification-Recommender/
│
├── topic_diversification.py
├── README.md
└── (optional) news_dataset.csv
```

---

## Key Concepts Used

| Concept              | Purpose                |
| -------------------- | ---------------------- |
| LDA                  | Extract latent topics  |
| Cosine Similarity    | Measure relevance      |
| MMR                  | Reduce redundancy      |
| Topic-Quota          | Enforce topic coverage |
| Precision/Recall     | Measure accuracy       |
| Intra-list Diversity | Measure variety        |

---

## Why This Project Matters

Modern recommender systems must balance:

✔ Accuracy
✔ Personalization
✔ Diversity
✔ Fair exposure

This project demonstrates how diversification can improve recommendation quality beyond simple similarity ranking.

---

## Possible Improvements

* Add visualization of topic distributions
* Use TF-IDF instead of CountVectorizer
* Replace LDA with BERTopic or Neural Topic Models
* Integrate collaborative filtering
* Add real dataset (News, Movies, E-commerce)
* Deploy as API (Flask/FastAPI)


