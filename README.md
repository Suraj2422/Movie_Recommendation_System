# Movie Recommendation System

Content-based movie recommender built with the TMDB movie metadata dataset and a Streamlit front end.

## Overview

This project recommends movies by comparing a selected title against the rest of the catalog using cosine similarity over a bag-of-words representation of each movie's combined metadata.

The app:

- lets the user pick a movie from a dropdown
- returns the 5 most similar titles
- shows poster images fetched from TMDB

## How It Works

The notebook prepares the recommendation data in a few steps:

1. Loads the TMDB movies and credits CSV files.
2. Merges the datasets on title.
3. Keeps the relevant columns: movie ID, title, overview, genres, keywords, cast, and crew.
4. Extracts text features from genres, keywords, cast, and director.
5. Combines those features into a single tags field.
6. Vectorizes the tags with CountVectorizer.
7. Computes a cosine similarity matrix.
8. Saves the prepared movie table and similarity matrix as pickle files.

The Streamlit app reads those saved artifacts from the model directory:

- model/movie_list.pkl
- model/similarity.pkl

## Project Structure

```text
app.py                       # Streamlit app
model/                       # Saved recommendation artifacts
notebook86c26b4f17.ipynb     # Data preparation and model-building notebook
_build/tmdb-movie-metadata/  # TMDB source CSV files
```

## Requirements

- Python 3.9 or newer
- streamlit
- requests
- pandas
- scikit-learn

## Installation

Install the dependencies in your virtual environment:

```bash
pip install streamlit requests pandas scikit-learn
```

## Run The App

Start the Streamlit interface from the project root:

```bash
streamlit run app.py
```

## Regenerate The Model Files

If the pickle files in the model folder are missing, open and run the notebook that builds the dataset and saves the artifacts again. The app will not start until both pickle files are present.

## Data Source

The project uses the TMDB movie metadata dataset:

- tmdb_5000_movies.csv
- tmdb_5000_credits.csv

## Notes

- Poster images are retrieved live from TMDB, so the app needs internet access.
- The recommendation quality depends on the text metadata available in the dataset.
