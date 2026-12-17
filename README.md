# 🎬 CineMatch — Movie Recommendation System



## 📌 Project Overview

CineMatch is a personal Data Science and Machine Learning project focused on building a movie recommendation system.

The main goal is to understand user preferences, analyze movie ratings, and build a system that provides relevant movie recommendations.

I started this project to improve my practical skills in data analysis, machine learning, and recommendation systems by working with a real-world dataset.

🚧 This project is currently in development.

## 🎯 Project Objectives

- Explore and understand movie rating data.
    
- Analyze user behavior and movie popularity.
    
- Identify patterns in movie preferences.
    
- Build and compare different recommendation methods.
    
- Evaluate the performance of recommendation models.
    
- Develop an interactive application for movie recommendations.
    

## 🛠️ Technologies & Tools

- **Programming:** Python
    
- **Data Analysis:** Pandas, NumPy
    
- **Data Visualization:** Matplotlib
    
- **Development Environment:** VS Code, Jupyter Notebook
    
- **Version Control:** Git, GitHub
    

## 📂 Dataset

This project uses the [MovieLens Latest Small Dataset](https://grouplens.org/datasets/movielens/latest/), provided by GroupLens.

The dataset consists of four CSV files:

|Dataset|Records|Description|
|---|---|---|
|`movies.csv`|9,742|Movie titles and genres|
|`ratings.csv`|100,836|User ratings|
|`tags.csv`|3,683|User-generated movie tags|
|`links.csv`|9,742|IMDb and TMDB identifiers|

### Dataset Overview

|Metric|Value|
|---|---|
|🎬 Total movies|9,742|
|👥 Unique users|610|
|⭐ Total ratings|100,836|
|🍿 Rated movies|9,724|
|📭 Movies without ratings|18|
|📏 Rating scale|0.5 – 5.0|

---

## 🔍 Project Workflow

### 1. Data Understanding

I started by exploring the datasets to understand their structure, content, and relationships.

- Checked dataset dimensions.
    
- Analyzed column names and data types.
    
- Identified missing values.
    
- Calculated descriptive statistics.
    
- Explored relationships between datasets.
    

### 2. Data Integrity and Dataset Relationships

Before starting the exploratory analysis, I checked the quality and consistency of the data.

The main checks included:

- Movie identifier uniqueness
    
- Duplicate observations
    
- Unique users and rated movies
    
- Rating range
    
- Referential integrity
    
- Duplicate user-movie pairs
    

#### Key Findings

- Movie identifiers are unique in the `movies` and `links` datasets.
    
- No exact duplicate observations were found.
    
- All movie identifiers in `ratings` and `tags` exist in `movies`.
    
- Movies and links have a one-to-one relationship.
    
- No duplicate user-movie pairs were detected.
    
- 18 movies have no ratings.
    

I decided to keep the movies without ratings because they can still be used in a content-based recommendation system.

---

## 📊 Exploratory Data Analysis (EDA)

The purpose of this stage is to understand the data, identify patterns, and make better decisions before building the recommendation models.

### 3.1 ⭐ Rating Distribution Analysis

I analyzed how users rate movies by calculating descriptive statistics, rating frequencies, percentages, and skewness.

I also created a bar chart to visualize the rating distribution.

|Metric|Value|
|---|---|
|Mean|3.50|
|Median|3.50|
|Mode|4.00|
|Standard deviation|1.04|
|Minimum|0.5|
|Maximum|5.0|
|Skewness|-0.637|

#### Key Findings

- The most frequent rating is 4.0, representing 26.60% of all ratings.
    
- Approximately 48.18% of ratings are between 4.0 and 5.0.
    
- Integer ratings are more frequent than fractional ratings.
    
- The distribution is negatively skewed, with ratings concentrated toward higher values.
    

Users tend to give relatively high ratings. However, further analysis is needed to understand the reasons behind this pattern.

### 3.2 🎥 Movie Popularity and Rating Analysis

In this section, I analyzed movies based on two main metrics:

- **Rating count:** the number of ratings received by a movie.
    
- **Average rating:** the average score assigned by users.
    

I used `groupby()` and `agg()` to calculate these metrics and merged the results with the movie metadata.

#### 🔥 Top 5 Most Frequently Rated Movies

|Movie|Rating Count|
|---|---|
|Forrest Gump (1994)|329|
|The Shawshank Redemption (1994)|317|
|Pulp Fiction (1994)|307|
|The Silence of the Lambs (1991)|279|
|The Matrix (1999)|278|

#### 🏆 Top 5 Highest-Rated Movies

Only movies with at least 50 ratings were included in this ranking.

|Movie|Average Rating|Rating Count|
|---|---|---|
|The Shawshank Redemption (1994)|4.429|317|
|The Godfather (1972)|4.289|192|
|Fight Club (1999)|4.273|218|
|Cool Hand Luke (1967)|4.272|57|
|Dr. Strangelove (1964)|4.268|97|

I used a minimum threshold of 50 ratings because an average based on very few ratings may not be reliable enough for ranking movies.

### 3.3 📈 Rating Count Distribution

I analyzed the distribution of rating counts per movie using descriptive statistics and a histogram.

|Metric|Value|
|---|---|
|Mean|10.37|
|Median|3|
|Standard deviation|22.40|
|Minimum|1|
|Maximum|329|
|First quartile (25%)|1|
|Third quartile (75%)|9|
|Skewness|5.24|

#### Key Findings

- At least 25% of rated movies received only one rating.
    
- At least 50% received no more than 3 ratings.
    
- At least 75% received no more than 9 ratings.
    
- The distribution is highly right-skewed.
    

Most movies receive relatively few ratings, while a small number of movies receive many ratings. This pattern is known as a **long-tail distribution**.

This distribution may create several challenges when building a recommendation system:

- Data sparsity
    
- Popularity bias
    
- Rating reliability
    

### 3.4 🔗 Relationship Between Popularity and Average Rating

I wanted to understand whether more popular movies also tend to receive higher average ratings.

To investigate this relationship, I calculated the Pearson correlation coefficient and created a scatter plot.

**Pearson correlation: 0.127**

#### Key Findings

- There is a weak positive correlation between rating count and average rating.
    
- Popularity alone is not a strong indicator of perceived movie quality.
    
- Movies with fewer ratings show greater variability in their average ratings.
    

Based on these results, I plan to consider both rating count and average rating when building the popularity-based recommendation system.

---

## 📉 Visualizations

The following visualizations have been created so far:

- Bar chart — Distribution of Movie Ratings
    
- Histogram — Distribution of Rating Counts per Movie
    
- Scatter plot — Relationship Between Movie Popularity and Average Rating
    

---

## 🗺️ Project Roadmap

### Data Preparation

- Project definition
    
- Data collection
    
- Data understanding
    
- Data integrity checks
    
- Dataset relationship validation
    

### Exploratory Data Analysis

- Rating distribution analysis
    
- Movie popularity analysis
    
- Rating count distribution
    
- Correlation analysis
    
- User behavior analysis
    
- Genre analysis
    
- Temporal analysis
    

### Data Engineering

- SQL and database integration
    
- Feature engineering
    
- User-item matrix construction
    

### Recommendation Systems

- Popularity-based recommendation system
    
- Content-based filtering
    
- Collaborative filtering
    
- Hybrid recommendation system
    

### Model Evaluation & Deployment

- Model evaluation
    
- Model comparison
    
- Interactive dashboard
    
- Application deployment
    
- Final documentation
    

---

## 🚀 Future Improvements

In the next stages, I plan to build and compare different recommendation methods, starting with a simple popularity-based approach and continuing with more personalized recommendation models.

The final goal is to develop an interactive application where users can explore movies and receive recommendations based on their preferences.

## 🧠 What I Am Learning

Through this project, I am improving my practical skills in:

- Data cleaning and preprocessing
    
- Exploratory data analysis
    
- Data aggregation and transformation
    
- Statistical analysis
    
- Data visualization
    
- Data interpretation
    
- Analytical thinking and problem-solving
    
- Recommendation systems
    

## 📚 Data Source

[MovieLens Dataset — GroupLens Research](https://grouplens.org/datasets/movielens/)

## 👩‍💻 Author

**Madalina Bacoșcă**

Aerospace Engineering Graduate | Aspiring Data Scientist | Python & Machine Learning Enthusiast

---

_This project is part of my Data Science and Machine Learning portfolio._