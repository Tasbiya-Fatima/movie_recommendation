🎬 Movie Recommendation System

A Machine Learning based Movie Recommendation System built using Python in Jupyter Notebook.
This project recommends movies to users based on similarity between movies using content-based filtering.

📌 Project Overview

The Movie Recommendation System suggests movies similar to a selected movie by analyzing:

Genre

Keywords

Cast

Crew

Overview

It uses Natural Language Processing (NLP) and Cosine Similarity to find related movies.

🚀 Technologies Used

Python 🐍

Jupyter Notebook

Pandas

NumPy

Scikit-learn

NLTK

CountVectorizer

Cosine Similarity

📂 Dataset

This project uses the TMDB 5000 Movie Dataset from Kaggle.

Dataset Files:

tmdb_5000_movies.csv

tmdb_5000_credits.csv

⚙️ How It Works

Merge movie and credits datasets.

Select important features (genres, cast, crew, keywords, overview).

Perform text preprocessing:

Tokenization

Lowercasing

Removing spaces

Convert text into vectors using CountVectorizer.

Calculate similarity using Cosine Similarity.

Recommend top 5 similar movies.

🧠 Recommendation Logic

If a user selects a movie:

recommend("Avatar")

The system:

Finds the movie index

Checks similarity scores

Sorts movies by similarity

Returns top 5 recommended movies

📊 Example Output

If input is:

Avatar

Output might be:

1. John Carter
2. Guardians of the Galaxy
3. Star Trek
4. Avengers
5. Jupiter Ascending
📁 Project Structure
Movie-Recommendation-System/
│
├── Movie_Recommendation.ipynb
├── tmdb_5000_movies.csv
├── tmdb_5000_credits.csv
├── movies.pkl
├── similarity.pkl
└── README.md
🎯 Features

✅ Content-based recommendation
✅ Fast similarity search
✅ Clean and structured notebook
✅ Beginner-friendly ML project

📌 Future Improvements

Add Collaborative Filtering

Deploy using Flask / Streamlit

Add Poster Display using TMDB API

Improve recommendation accuracy

💡 Learning Outcomes

Through this project, you will learn:

NLP preprocessing

Feature engineering

Vectorization techniques

Cosine similarity

Model serialization using pickle

Real-world ML project workflow
