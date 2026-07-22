# Netflix Movies & TV Shows Dataset Analysis

## Dataset Overview
The Netflix Movies & TV Shows dataset contains information about content available on Netflix, including Movies and TV Shows. It provides details such as title, director, cast, country, release year, rating, duration, genre, and description. The dataset contains **8,807 records** and **12 features**.

---

## Business Problem
Netflix wants to predict whether new content should be released as a **Movie** or **TV Show** based on its features such as genre, duration, release year, country, and content rating. This can help Netflix make informed content planning and production decisions.

---

## Machine Learning Problem
**Type:** Classification

### Justification
This is a **Classification** problem because the objective is to predict whether a piece of content belongs to one of two categories:
- Movie
- TV Show

Since the target variable consists of predefined categories rather than numerical values, Classification is the most suitable Machine Learning approach.

---

## Target Variable
**type**

Possible values:
- Movie
- TV Show

---

## Key Features
- release_year
- listed_in (Genre)
- duration
- rating
- country
- director

---

## Dataset Exploration

- Number of rows: **8,807**
- Number of columns: **12**
- Data types:
  - Object: 11
  - Integer: 1 (release_year)

---

## Missing Values

The dataset contains missing values in several columns:

- director: 2,634
- cast: 825
- country: 831
- date_added: 10
- rating: 4
- duration: 3

---

## Three Key Observations

1. Movies dominate the dataset, with **6,131 Movies** compared to **2,676 TV Shows**.

2. The **director** column contains the highest number of missing values (2,634), indicating that director information is unavailable for many titles.

3. Most of the content was released between **2017 and 2020**, showing that Netflix's catalog mainly focuses on recent productions.
