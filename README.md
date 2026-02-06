🎬 Movie Rating Prediction using Machine Learning

This project builds an end-to-end Machine Learning regression pipeline to predict the average user rating of a movie using its metadata and historical user behavior.

The goal is to understand how simple ML models can estimate content quality — a foundational step in real-world recommendation systems.

📌 Problem Statement

Given movie metadata such as:

Genres

Release year

Popularity (number of ratings)

Can we predict the average user rating of a movie?

This is framed as a supervised regression problem, where the target variable is the movie’s average rating.

📊 Dataset

The project uses the MovieLens (small) dataset, which contains real user ratings.

Files used:

movies.csv → movie titles and genres

ratings.csv → user ratings for movies

Unnecessary files (e.g., tags, links) were intentionally excluded to keep the project focused.

🧠 Approach
1. Data Preparation

Aggregated user ratings at the movie level

Computed:

Average rating (target variable)

Number of ratings (popularity feature)

2. Feature Engineering

Extracted release year from movie titles

One-hot encoded movie genres

Combined all features into a clean ML-ready dataset

3. Model Training

Split data into training and testing sets

Trained a Linear Regression model as a baseline

4. Model Evaluation

The model was evaluated using:

MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error)

These metrics help measure average prediction error and penalize large mistakes.

📈 Results

The model is able to predict movie ratings with reasonable accuracy

Predictions are typically within ±0.6–0.8 rating points

Genre and popularity play a noticeable role in influencing ratings

While simple, this approach demonstrates how metadata-based prediction works in practice.

🔮 Real-World Prediction

The trained model can also predict ratings for new, unseen movies by providing:

Release year

Estimated popularity

Genre information

This mirrors how early-stage recommendation systems estimate content quality before ranking or recommending items.

🛠️ Tech Stack

Python

Pandas, NumPy

Scikit-learn

Matplotlib

🚀 Future Improvements

Use advanced models (Random Forest, Gradient Boosting)

Add user-based collaborative filtering

Build a recommendation layer on top of predictions

Deploy using Streamlit for interactive predictions

📌 Key Takeaway

Even simple machine learning models, when built end-to-end, can uncover meaningful patterns and form the foundation of real-world recommendation systems.
