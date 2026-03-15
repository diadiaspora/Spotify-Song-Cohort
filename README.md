# Spotify Song Cohort Analysis

## Project Overview
This project focuses on creating cohorts of songs to enhance music recommendations. Using data from Spotify's API for all Rolling Stones albums, the goal is to analyze song features and group similar tracks, helping streaming services provide personalized content to users.

Spotify, a leading Swedish audio streaming service, has over 456 million monthly active users, including more than 195 million paid subscribers. Personalized recommendations are key to maintaining user engagement and satisfaction.

## Problem Objective
As a data scientist, the main objective is to:
- Perform exploratory data analysis (EDA) to understand song characteristics.
- Conduct cluster analysis to group songs into meaningful cohorts.
- Identify factors influencing song popularity and recommend albums based on analysis.

## Data Description
The dataset includes the following features for each song:
- `name` – Song name
- `album` – Album name
- `release_date` – Release date of the album
- `track_number` – Order of the song in the album
- `id` – Unique Spotify ID
- `uri` – Spotify URI
- `acousticness` – Confidence that track is acoustic (0.0–1.0)
- `danceability` – Suitability for dancing (0.0–1.0)
- `energy` – Perceptual measure of intensity/activity (0.0–1.0)
- `instrumentalness` – Likelihood of being instrumental (0.0–1.0)
- `liveness` – Likelihood track was performed live (0.0–1.0)
- `loudness` – Overall loudness in dB
- `speechiness` – Presence of spoken words (0.0–1.0)
- `tempo` – Beats per minute (BPM)
- `valence` – Musical positivity (0.0–1.0)
- `popularity` – Popularity score (0–100)
- `duration_ms` – Duration in milliseconds

## Steps Performed
1. **Data Inspection & Cleaning**  
   - Checked for duplicates, missing values, irrelevant entries, and outliers.  
   - Cleaned and refined the data for analysis.

2. **Exploratory Data Analysis & Feature Engineering**  
   - Visualized relationships between song features and popularity.  
   - Identified patterns and trends in the dataset.  
   - Highlighted two albums recommended based on the number of popular songs.

3. **Cluster Analysis**  
   - Determined the optimal number of clusters.  
   - Applied suitable clustering algorithms to group songs.  
   - Defined each cluster based on musical features.

4. **Insights & Recommendations**  
   - Provided actionable insights on song characteristics and cohorts.  
   - Discussed the significance of dimensionality reduction techniques.  
   - Shared recommendations for improving song recommendations.

## Technologies & Tools
- Python (Pandas, NumPy)
- Matplotlib & Seaborn for visualization
- Scikit-learn for clustering and dimensionality reduction

## Outcome
The project successfully created song cohorts, providing valuable insights into feature-based grouping of tracks and informing recommendation strategies for music streaming platforms.

## GitHub Repository
[View the full code and analysis on GitHub](https://github.com/diadiaspora/Spotify_Song_Cohort)
