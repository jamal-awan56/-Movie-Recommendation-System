🎬 Movie Recommendation System

This project implements a Movie Recommendation System using the MovieLens 100K dataset.
It compares three popular recommendation approaches:

User-Based Collaborative Filtering (User-CF)

Item-Based Collaborative Filtering (Item-CF)

Matrix Factorization (SVD)

Finally, it evaluates models using Precision@K and visualizes performance with comparison graphs.

📂 Dataset

Dataset: MovieLens 100K

Contains 100,000 ratings from 943 users across 1,682 movies.

Includes metadata such as movie titles, genres, and release dates.

⚙️ Features

✅ User-Based Collaborative Filtering

✅ Item-Based Collaborative Filtering

✅ Matrix Factorization with SVD

✅ Precision@K evaluation metric

✅ Performance visualization (bar plots)

✅ Easily extendable for other datasets

📊 Results (Sample Precision@5)
Model	Precision@5
User-CF	0.40
Item-CF	0.46
SVD	0.52

🔹 Results may vary depending on random users chosen for testing.

🚀 Installation & Setup
1. Clone the Repository
git clone https://github.com/<your-username>/movie-recommendation-system.git
cd movie-recommendation-system

2. Install Dependencies
pip install -r requirements.txt


requirements.txt:

pandas
numpy
scikit-learn
scipy
matplotlib

3. Run the Notebook

Open Google Colab or Jupyter Notebook

Upload the dataset into /content/ml-100k/ (Colab) or project folder (local)

Run the steps in Movie_Recommendation_System.ipynb

🖥️ Project Workflow

Load and preprocess MovieLens dataset

Create User–Item Matrix

Build User-CF model using cosine similarity

Build Item-CF model using item similarity

Apply Matrix Factorization (SVD)

Evaluate recommendations with Precision@K

Compare models with visual graphs

📌 Example Output
User-Based Recommendations for User 1:
- Star Wars (1977)
- Raiders of the Lost Ark (1981)
- Empire Strikes Back, The (1980)

Item-Based Recommendations for User 1:
- Return of the Jedi (1983)
- Jurassic Park (1993)

SVD Recommendations for User 1:
- Fargo (1996)
- Contact (1997)

📈 Visualization

Bar chart comparing average Precision@5 across models:
