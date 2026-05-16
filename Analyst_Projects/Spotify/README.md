# 🎵 Spotify Data Analysis Project

A data analysis project exploring trends, correlations, and patterns across a large Spotify tracks dataset and a genre-level features dataset.

---

## 📁 Datasets

| File | Description |
|------|-------------|
| `tracks.csv` | Track-level data including audio features, popularity, and release dates |
| `SpotifyFeatures.csv` | Genre-level data with audio features and popularity scores |

---

## 🔍 Project Overview

This project walks through a full exploratory data analysis (EDA) pipeline on Spotify music data, covering data cleaning, correlation analysis, regression plots, temporal trends, and genre comparisons.

---

## 📌 Key Sections

### 1. Data Exploration & Cleaning
- Loaded and inspected the tracks dataset (~586,000 rows)
- Identified and noted 71 null values in the `name` column
- Examined the 10 least popular and 10 most popular songs (popularity > 90)
- Converted `duration_ms` to seconds and dropped the original column

### 2. Correlation Analysis
- Generated a Pearson correlation matrix across all numeric audio features
- Visualized with a seaborn heatmap using the `inferno` color palette
- Key findings:
  - **Energy & Loudness**: strong positive correlation (0.8)
  - **Energy & Acousticness**: strong negative correlation (-0.7)
  - **Danceability & Valence**: moderate positive correlation (0.5)

### 3. Regression Plots
- Sampled 0.4% of the dataset for regression visualization
- Plotted **Loudness vs Energy** — confirms strong positive relationship
- Plotted **Popularity vs Acousticness** — confirms negative trend; more acoustic tracks tend to be less popular

### 4. Temporal Trends
- Parsed release dates and extracted year values
- Visualized number of songs released per year using a histogram
- Plotted average track duration by year using bar and line plots

### 5. Genre Analysis
- Loaded the `SpotifyFeatures.csv` dataset
- Visualized average track duration by genre — Children's Music shortest, World Music longest
- Identified the top 10 genres by popularity score

---

## 🛠️ Libraries Used

- `pandas` — data manipulation
- `numpy` — numerical operations
- `matplotlib` — plotting
- `seaborn` — statistical visualizations

---

## ▶️ How to Run

1. Clone the repository
2. Place `tracks.csv` and `SpotifyFeatures.csv` in the project directory
3. Open `Spotify_Project.ipynb` in Jupyter Notebook or VS Code
4. Run all cells top to bottom
