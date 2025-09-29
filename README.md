# Steam Dataset Analysis

This project provides a comprehensive analysis of video game data sourced from the Steam platform. It covers the full data analysis workflow, including data cleaning and preprocessing, aggregation of key metrics, exploratory data analysis (EDA), and unsupervised clustering of games. The repository contains Jupyter Notebooks demonstrating each step, from transforming raw CSV data into structured Parquet files, to generating insightful visualizations and uncovering trends in pricing, popularity, and genre distribution. The analysis aims to reveal patterns in game releases, user and critic scores, and market dynamics, offering valuable insights for researchers, developers, and enthusiasts interested in the Steam ecosystem.

## Project Structure

- `data/`
  - `raw/` - raw data (CSV)
  - `processed/` - cleaned and prepared data (Parquet)
  - `aggregates/` - aggregated data by developer, publisher, and month (Parquet)
- `notebooks/`
  - `01_data_cleaning.ipynb` - data cleaning and preparation
  - `02_aggregations.ipynb` - data aggregation
  - `03_eda.ipynb` - exploratory data analysis
  - `04_clusterization.ipynb` - game clustering
- `images/` - sample visualizations and figures for README
- `requirements.txt` - list of required Python libraries

## Quick Start

1. Clone the repository and navigate to the project folder.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the desired Jupyter Notebook from the `notebooks/` folder and follow the instructions.

## Data Description

- **raw/games_data.csv** - original dataset with Steam game information.
- **processed/games_processed_data.parquet** - cleaned and processed data.
- **aggregates/** - aggregated data by developer, publisher, and month.

## Technologies Used
- Python (pandas, numpy, matplotlib, seaborn, scikit-learn, etc.)
- Jupyter Notebook
- Parquet/CSV for data storage

## Sample Visualizations

Below are some example visualizations generated during the analysis:

![Prices Distribution by Year](images/prices_distribution_by_year.png)
*Box plot showing the distribution of Steam game prices by year.*

![Metacritic vs. Users](images/metacritic_vs_users.png)
*Violin plot comparing the distribution of user scores and Metacritic scores for video games.*

![Games Count Dynamics](images/time_series.png)
*Line chart showing the monthly count of games released on Stem with notable growth after 2014 and during the COVID-19 period.*

![Topic Analysis](images/topics.png)
![Market Share](images/market_share.png)
*Visualization of various game genres and their market shares.*

![Tags Word Cloud](images/tags_word_cloud.png)
*Word cloud visualization of Steam game tags. The words are arranged in varying sizes and colors to reflect their frequency in the dataset.*

## Contacts
Author: Illia Khoroshko

---

_This project was created for the analysis and visualization of video game data from the Steam platform._
