Welcome to the triplethreat wiki!

# Project name: 
Movie Recommendation System

# Team info: 
Theresa Katele (tkatele@angelo.edu), Aicha Ndir (andir@angelo.edu), Seoyoung Jung (sysilove1526@gmail.com) 

# Project description: 
The goal of this project is to try and predict what the user might enjoy based on titles they might have seen using demographic, content and collaborative filtering such as country, genres and tags. 

# Dataset: 
The Netflix Movies and TV Shows dataset is 3.4 MB in size and contains around 9,000 titles. Its features include the title, director, cast, country, release year, rating, duration, genre, description, and date added. It was likely sourced from Netflix or a third-party aggregator, with the purpose of analyzing Netflix content and predicting user preferences.

The IMDB Movie dataset is 438.1 kB and includes the top 1,000 movies and TV shows. It features information such as the title, rating, genre, director, cast, year, country, duration, and plot. Provided by IMDB, this dataset is used to analyze top-rated movies and predict ratings based on the available features.

### Key Features:
Ratings: User-provided ratings on a 1-5 star scale, representing the degree to which a user enjoyed a movie.
Tags: User-applied labels that provide additional context about movies, such as themes, genres, or moods.
Movies: Information about the movies, including titles and metadata like genres and release dates.
Users: Anonymized user information to allow for personalized recommendation modeling.
### Purpose:
The purpose of this dataset is to support research on recommendation systems, allowing experimentation with collaborative filtering, content-based filtering, and hybrid models. This small version is ideal for educational purposes and projects like ours, focusing on recommendation techniques within a manageable size.
The dataset is regularly updated, and previous versions are not archived, but stable download links ensure consistent access for research and development.

# Project details: 
1. Download and perform data exploration on the MovieLens dataset to understand its structure.
2. Data wrangling: Handle missing values, encode categorical features (e.g., genres), and normalize the data.
3. Implement demographic filtering by analyzing movie trends and preferences within different user demographics.
4. Build a content-based filtering model using movie attributes such as genres, tags, and descriptions.
5. Develop collaborative filtering models by breaking down the ratings matrix to uncover hidden patterns.
6. Integrate all approaches into a hybrid recommendation system that combines collaborative and content-based filtering.
7. Evaluate model performance using appropriate metrics like precision, recall, and RMSE.
8. Visualize results and report findings, highlighting insights from the recommendation models.

# References:
Getting Started with a Movie Recommendation System by Ibtesam Ahmed
(https://www.kaggle.com/code/ibtesama/getting-started-with-a-movie-recommendation-system/notebook#The-Age-of-Recommender-Systems)