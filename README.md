# Music Recommender System 🎵

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Spotify](https://img.shields.io/badge/Spotify-1DB954?style=for-the-badge&logo=spotify&logoColor=white)

A personalized music recommendation system built using the **Spotify 2023 Dataset**. This project leverages Collaborative Filtering (ALS) and a Popularity-based baseline to generate Top-N track recommendations for users.

## 🚀 Overview

The system aims to solve the "Next Track" recommendation problem by analyzing user interaction patterns. It simulates a population of **1,000 active listeners** interacting with nearly **1,000 top Spotify tracks**.

### Key Features
- **Collaborative Filtering:** Implemented using Matrix Factorization (Alternating Least Squares).
- **Popularity Baseline:** A robust baseline that recommends globally trending tracks.
- **Interaction Simulation:** Real-world sparsity simulation (~97.45%).
- **Evaluation Suite:** Comprehensive metrics including Precision@K, Recall@K, NDCG@K, and HitRate@K.

## 📊 Dataset

The project uses the `spotify-2023.csv` dataset, which contains information about the most streamed songs on Spotify in 2023, including:
- Track Name & Artist(s)
- Stream Counts
- Release Date
- Musical attributes (BPM, Key, Mode, etc.)

## 🛠️ Installation & Requirements

Ensure you have Python installed. You can install the required libraries using:

```bash
pip install implicit scipy pandas numpy matplotlib seaborn scikit-learn
```

### Files Structure
- `RecommenderSystem.ipynb`: Main implementation notebook.
- `spotify-2023.csv`: Input dataset.
- `README.md`: Project documentation.

## 💻 Usage

1. Clone this repository.
2. Place `spotify-2023.csv` in the project root.
3. Open `RecommenderSystem.ipynb` in Jupyter or VS Code.
4. Run all cells sequentially to:
   - Load and clean data.
   - Simulate user-item interactions.
   - Train the ALS and Popularity models.
   - Evaluate performance and view recommendations.

## 📈 Evaluation Results

The models were evaluated on a 20% held-out test set per user.

| Metric | ALS Model | Popularity Baseline |
| :--- | :--- | :--- |
| **Precision@10** | 0.0139 | 0.0238 |
| **Recall@10** | 0.0290 | 0.0527 |
| **NDCG@10** | 0.0232 | 0.0406 |
| **HitRate@10** | 0.1300 | 0.2120 |

> **Note:** In this simulation, the Popularity Baseline performs better due to the power-law distribution of music streaming counts.

## 🎧 Sample Recommendations

### USER 11
**Recently Listened:**
- *Calm Down* - Rema, Selena Gomez
- *Starboy* - The Weeknd
- *Riptide* - Vance Joy

**Recommended:**
- *Before You Go* - Lewis Capaldi
- *As It Was* - Harry Styles
- *Sunflower* - Post Malone

---
Developed as part of the CM4150 Recommender Systems Assignment.
