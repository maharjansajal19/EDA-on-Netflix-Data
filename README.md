# Netflix Data Analysis & Machine Learning Implementation

This project focuses on **Exploratory Data Analysis (EDA)** and **Machine Learning modeling** on the Netflix dataset to understand content trends, categorize shows/movies, and build intelligent models such as **classification, clustering, and recommendation systems**.

---

## Project Overview

The notebook performs the following tasks:

* Clean and preprocess Netflix dataset
* Perform detailed Exploratory Data Analysis (EDA)
* Train multiple Machine Learning models
* Apply clustering with meaningful cluster names (not just numeric labels)
* Save trained models and test them later

This project is suitable for **data analysis**, **ML practice**, and **portfolio/demo purposes**.

---

## Dataset

The dataset contains information about Netflix titles, including:

* Title
* Type (Movie / TV Show)
* Director
* Cast
* Country
* Release year
* Rating
* Duration
* Genres (listed_in)
* Description

> Dataset is preprocessed inside the notebook (missing values, text cleaning, type conversion).

---

## Exploratory Data Analysis (EDA)

Some of the EDA performed includes:

* Distribution of Movies vs TV Shows
* Content growth over the years
* Most common genres on Netflix
* Country-wise content distribution
* Duration analysis (movies & shows)
* Rating distribution
* Keyword frequency analysis using text data

Visualizations used:

* Bar plots
* Histograms
* Word frequency analysis

---

## Machine Learning Models

### 1. Classification

Used to classify content such as:

* Movie vs TV Show
* Genre-based classification

Algorithms:

* Logistic Regression
* Random Forest Classifier
* TF-IDF + ML models for text-based classification

---

### 2. Clustering

Used to group similar content based on:

* Genres
* Description keywords

Techniques:

* TF-IDF Vectorization
* K-Means Clustering

Enhancements:

* Optimal cluster selection (Elbow / Silhouette Score)
* Human-readable **cluster names** instead of numeric labels

---

### 3. Recommendation System

A **content-based recommendation system** that:

* Uses TF-IDF on descriptions and genres
* Calculates similarity using cosine similarity
* Recommends similar movies/shows based on a selected title

---

## Model Saving & Testing

* Trained models are saved using `joblib`
* Models can be reloaded for testing or inference
* Enables reuse without retraining

---

## Conclusion

This project demonstrates the effective use of EDA and Machine Learning on Netflix data to uncover content trends and insights. By applying NLP-based techniques, the project successfully implements classification, clustering, and a content-based recommendation system, with clustering results enhanced using meaningful, human-readable labels.

Overall, the project showcases how data science and machine learning can be used to analyze streaming platforms and build intelligent, reusable models, providing a solid foundation for future improvements and deployment.
