# TrendPulse â€“ Trending News Data Pipeline

A Python-based data pipeline that collects trending stories from Hacker News, cleans and processes the data, performs exploratory data analysis, and generates visualizations to identify content trends.

## Project Overview

TrendPulse is a four-stage data pipeline built using Python. It uses the Hacker News Firebase API to collect trending stories across different categories and transforms raw data into meaningful insights through data cleaning, analysis, and visualization.

## Key Features

- Collects trending stories using the Hacker News API.
- Categorizes stories into Technology, World News, Sports, Science, and Entertainment.
- Handles missing values, duplicate records, and inconsistent data.
- Performs statistical analysis using NumPy and Pandas.
- Identifies popular categories, top authors, and frequently occurring keywords.
- Generates visual reports using Matplotlib.

## Technologies Used

- Python
- Hacker News Firebase API
- Requests
- Pandas
- NumPy
- Matplotlib

## Project Workflow

### Stage 1: Data Collection
**File:** `task1_data_collection.py`

- Fetches top stories from the Hacker News API.
- Categorizes stories based on keywords.
- Collects story ID, title, category, score, comments, author, and collection timestamp.
- Saves the collected data in JSON format.

### Stage 2: Data Cleaning
**File:** `task2_data_cleaning.py`

- Loads the collected JSON data.
- Handles missing and invalid values.
- Removes duplicate stories.
- Normalizes text, categories, and timestamps.
- Exports the cleaned dataset as a CSV file.

### Stage 3: Data Analysis
**File:** `task3_data_analysis.py`

- Uses Pandas and NumPy for data analysis.
- Calculates category-wise statistics.
- Identifies top authors.
- Analyzes frequently occurring keywords.
- Exports analysis results as CSV files.

### Stage 4: Data Visualization
**File:** `task4_visualization.py`

- Generates charts using Matplotlib.
- Visualizes category distribution.
- Compares category-wise story scores.
- Displays the relationship between scores and comments.
- Highlights the top 10 stories.

## Project Structure

```text
TrendPulse/
â”‚
â”œâ”€â”€ data/
â”‚   â”œâ”€â”€ trends_20261214.json
â”‚   â”œâ”€â”€ trends_clean_20261214.csv
â”‚   â”œâ”€â”€ category_analysis.csv
â”‚   â”œâ”€â”€ top_authors.csv
â”‚   â””â”€â”€ keyword_frequency.csv
â”‚
â”œâ”€â”€ output/
â”‚   â”œâ”€â”€ category_distribution.png
â”‚   â”œâ”€â”€ category_scores.png
â”‚   â”œâ”€â”€ score_vs_comments.png
â”‚   â””â”€â”€ top_10_stories.png
â”‚
â”œâ”€â”€ task1_data_collection.py
â”œâ”€â”€ task2_data_cleaning.py
â”œâ”€â”€ task3_data_analysis.py
â”œâ”€â”€ task4_visualization.py
â”œâ”€â”€ .gitignore
â””â”€â”€ README.md
```

## Sample Results

The collected dataset contains 71 Hacker News stories.

| Category | Stories |
|---|---:|
| Technology | 25 |
| World News | 19 |
| Science | 15 |
| Entertainment | 12 |
| Sports | 0 |
| **Total** | **71** |

Additional analysis:
- Total comments: 7,946
- Average story score: 254.65
- Highest average category score: Science (407.20)

*Results represent the dataset collected on December 14, 2026.*

## Visualizations

### 1. Category Distribution
![Category Distribution](output/category_distribution.png)

### 2. Category-wise Scores
![Category Scores](output/category_scores.png)

### 3. Score vs Comments
![Score vs Comments](output/score_vs_comments.png)

### 4. Top 10 Stories
![Top 10 Stories](output/top_10_stories.png)

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/sahithibadugu17/TrendPulse.git
cd TrendPulse
```

### 2. Install dependencies

```bash
python -m pip install requests pandas numpy matplotlib
```

### 3. Run the pipeline

Execute the scripts in the following order:

```bash
python task1_data_collection.py
python task2_data_cleaning.py
python task3_data_analysis.py
python task4_visualization.py
```

## Future Enhancements

- Add automated daily data collection.
- Expand category classification.
- Build an interactive dashboard.
- Track trending topics over time.
- Integrate sentiment analysis.

## Author

**Sahithi Badugu**

B.Tech â€“ Computer Science and Engineering (AI & ML)

---

*TrendPulse â€“ Turning trending news into meaningful insights using Python.*
