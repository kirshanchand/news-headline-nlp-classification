# News Headline Analysis

> GitHub preview unavailable for large notebooks — click below to view the full notebook online.

&nbsp;
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14Q7TOdXqSCovN4_Pc79ussQeCX12lu0b)

An NLP-based machine learning project to classify 200K+ real-world news headlines into 11 meaningful topic categories using unsupervised clustering and supervised classification techniques, achieving 80% accuracy and F1-score of 0.76.

---

## Key Results

- 80% classification accuracy across 200K+ news headlines
- Weighted F1-score of 0.76 using Logistic Regression
- Logistic Regression outperformed Random Forest (65% accuracy)
- Identified 11 meaningful topic clusters using HDBSCAN and t-SNE
- Topics include Politics, Crime, Sports, Health, Business, and more

---

## Visuals

![Topic Clusters](visuals/topic_clusters.png)
![Logistic Regression Results](visuals/classification_report_logistic.png)
![Random Forest Results](visuals/classification_report_random_forest.png)

---

## Dataset

- 200,000+ real-world Australian news headlines
- Source: ABC News headline dataset
- Raw unstructured text data cleaned and preprocessed before modeling

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core programming language |
| SentenceTransformer | Generating sentence embeddings |
| TF-IDF | Traditional text vectorization |
| Scikit-learn | Model building and evaluation |
| HDBSCAN | Unsupervised topic clustering |
| t-SNE | Dimensionality reduction and visualization |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Data visualization |

---

## Project Structure

```
news-headline-analysis/
├── README.md
├── news_headline_analysis.ipynb
├── data/
│   └── headlines.csv
└── visuals/
    ├── topic_clusters.png
    ├── classification_report_logistic.png
    └── classification_report_random_forest.png
```

---

## Methodology

**1. Text Preprocessing**
- Tokenization and stopword removal
- TF-IDF vectorization for traditional text representation
- Sentence embeddings generated using SentenceTransformer (all-MiniLM-L12-v2)

**2. Unsupervised Clustering**
- Applied HDBSCAN clustering on sentence embeddings to group similar headlines
- Used t-SNE dimensionality reduction to visualize headline clusters in 2D
- Extracted topic keywords using C-TF-IDF and MMR diversity ranking
- Manually inspected and labeled 11 meaningful topic clusters

**3. Topic Categories Identified**
- Sports & Athletics
- Politics & Government
- Crime & Law Enforcement
- Rural & Agricultural Affairs
- International News
- Health & Medical
- Business & Economy
- Environment & Climate
- Indigenous Affairs
- Courts & Justice
- Community & Local News

**4. Supervised Classification**
- Trained Logistic Regression and Random Forest on sentence embeddings
- Used cluster labels as training targets
- 80/20 train-test split with stratification

**5. Model Evaluation**
- Metrics: Accuracy, Precision, Recall, F1-Score
- Logistic Regression: 80% accuracy, F1-score 0.76
- Random Forest: 65% accuracy, F1-score 0.56
- Logistic Regression selected as best model

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/kirshanchand/news-headline-nlp-classification
cd news-headline-nlp-classification
```

2. Install dependencies
```bash
pip install pandas numpy scikit-learn sentence-transformers matplotlib seaborn hdbscan jupyter
```

3. Launch Jupyter Notebook
```bash
jupyter notebook news_headline_classification.ipynb
```

---

## Skills Demonstrated

NLP · Sentence Transformers · TF-IDF · Text Classification · HDBSCAN ·
Unsupervised Learning · Logistic Regression · Random Forest ·
Model Evaluation · Python · Scikit-learn · Data Visualization

---

## Author

**Kirshan Chand**
MS Data Science — Drew University
kirshanchand@outlook.com
[LinkedIn](https://linkedin.com/in/kirshanchand) | [Portfolio](https://kirshanchand.github.io/Portfolio/)
