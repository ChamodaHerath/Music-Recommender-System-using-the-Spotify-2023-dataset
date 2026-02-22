Music Recommender System 

Project Overview
This project implements a Music Recommender System using the Spotify 2023 dataset. It utilizes Collaborative Filtering (Alternating Least Squares - ALS) and a Popularity-based baseline to recommend Top-10 tracks to users for personalized playlist generation.

How to Run
1. Ensure you have Python installed 
2. Place the following files in the same directory:
    - `RecommenderSystem.ipynb`
    - `spotify-2023.csv`
3. Open `RecommenderSystem.ipynb` 
4. Run all cells sequentially 

Libraries Required

- implicit
- scipy
- pandas
- numpy
- matplotlib & seaborn
- scikit-learn

Expected Output

1. Data Loading: Confirmation of dataset loading (e.g., `Users: 1000 | Items: 952`).
2. Interaction Simulation: Total interactions and sparsity percentage (e.g., `Sparsity: ~97.45%`).
3. Training Updates: Timestamps for ALS model training.
4. Evaluation Metrics Table: A comparison of ALS vs. Popularity Baseline across:
    - Precision@10
    - Recall@10
    - NDCG@10
    - HitRate@10
5. Visualization: A bar chart comparing the performance of both models.
6. Demo Recommendations: A list of "Recently Listened" tracks vs. "Recommended" tracks for sample users (Users 11 and 55).
