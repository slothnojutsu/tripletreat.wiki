Welcome to the triplethreat wiki!

# Project name
Analyzing TV Show Trends and Success with TMDB Data

# Team info
Theresa Katele (tkatele@angelo.edu), Aicha Ndir (andir@angelo.edu), Seoyoung Jung (sysilove1526@gmail.com) 

# Project description
The goal of this project is to analyze trends and predict success metrics for shows using metadata from the provided dataset. By focusing on regression, classification, and clustering, this project will uncover insights into factors that influence popularity, ratings, and user engagement.

# Dataset
Source: Kaggle website: https://www.kaggle.com/datasets/anujagrwl16/top-rated-movie-list-from-tmdb?resource=download&select=movies.csv this dataset includes metadata for shows and movies, such as title, release date, popularity, and user ratings. The data was initially collected for research and analysis of media trends, providing numerical and categorical features for exploratory and predictive tasks.

### Key Features:
Numerical:
* popularity: A measure of the show's overall popularity.
* vote_average: Average user rating on a numeric scale.
* vote_count: Number of user votes or ratings.

Categorical:
* name: Title of the show.
* first_air_date: Release date (to be transformed into a year for analysis).
* overview: A textual summary of the show (can be used for optional NLP-based insights).

Dataset Location:
Hosted in the /dataset folder of the GitHub: movies.csv https://github.com/slothnojutsu/tripletreat/blob/40a697ecb04a300da1014999a99287b2e08ef946/movies.csv
Optionally, a backup link will be provided via Google Drive on the colab.

The TMDB Movie dataset is 1.38 MB and includes 4064 TV shows. It features information such as the title, rating, genre, director, cast, year, country, duration, and plot. Provided by IMDB, this dataset is used to analyze top-rated movies and predict ratings based on the available features.

### Key Features
Ratings: User-provided ratings on a 1-5 star scale, representing the degree to which a user enjoyed a movie.
Tags: User-applied labels that provide additional context about movies, such as themes, genres, or moods.
Movies: Information about the movies, including titles and metadata like genres and release dates.
Users: Anonymized user information to allow for personalized recommendation modeling.
### Purpose:
To explore and predict popularity, ratings, and other success indicators of shows based on available metadata. This project avoids collaborative filtering and recommendation systems, focusing solely on regression, classification, and clustering as per class requirements.

# Project details
Key Objectives:
1. Exploratory Data Analysis:
* Analyze the distribution of popularity, vote_average, and vote_count.
* Explore relationships between popularity, ratings, and user engagement metrics.
* Derive and analyze trends based on first_air_date (transformed into release year).
2. Regression Analysis:
* Predict a show’s popularity based on features like vote_average, vote_count, and release year.
* Apply both single-variable and multiple-variable regression models.
3. Classification Tasks:
* Categorize shows into tiers of success (e.g., "High," "Moderate," "Low") based on thresholds in popularity or ratings.
* Use supervised learning models such as Decision Trees or K-Nearest Neighbors.
4. Clustering Analysis:
* Group shows into clusters based on features like ratings, popularity, and release year using K-Means clustering.
* Visualize clusters to uncover patterns and trends.
5. Performance Evaluation:
* Evaluate regression and classification models using metrics such as RMSE, precision, recall, and accuracy.
* Apply cross-validation techniques and bootstrap methods to ensure robustness.

# References
Getting Started with a Movie Recommendation System by Ibtesam Ahmed
(https://www.kaggle.com/code/ibtesama/getting-started-with-a-movie-recommendation-system/notebook#The-Age-of-Recommender-Systems)