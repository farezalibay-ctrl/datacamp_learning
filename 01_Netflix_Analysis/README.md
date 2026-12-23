# Netflix Data Analysis with Python

## 1. Project Overview

This project explores a Netflix dataset using Python to identify content patterns, analyze movie characteristics and create data visualizations.

The objective is to apply practical data analysis techniques and transform raw data into meaningful insights.

## 2. Business Questions

This project addresses the following questions:

- What are the most represented movie genres on Netflix?
- How are movie durations distributed for films released in 1990?
- How many short action movies were released during the 1990s?

## 3. Tools & Technologies

- **Python:** Data analysis and processing
- **Pandas:** Data manipulation and filtering
- **Matplotlib:** Data visualization

## 4. Dataset Overview

The dataset contains:

| Metric | Value |
|---|---:|
| Total titles | 4,812 |
| Movies | 4,677 |
| TV Shows | 135 |
| Variables | 11 |

## 5. Analysis & Visualizations

### A. Most Represented Movie Genres

A ranking of the 10 most represented genres among Netflix movies.

![Top 10 Movie Genres](Images/netflix_top_genres.png)


### B. Movie Duration Distribution – 1990

A histogram showing the distribution of movie durations among films released in 1990.

![Netflix Movie Duration 1990](Images/netflix_duration_1990.png)


### C. Short Action Movies – 1990s

Applied successive filters to identify short action movies:

| Filtering step | Number of movies |
|---|---:|
| All movies | 4,677 |
| Movies released during the 1990s | 183 |
| Action movies | 48 |
| Movies under 90 minutes | 7 |

## 6. Key Findings

- Drama and Comedy are the most represented movie genres in the dataset.
- 14 movies were released in 1990.
- Only 7 movies meet the selected criteria for short action movies released between 1990 and 1999.

## 7. Skills Developed

- Data exploration and inspection
- Data filtering with Pandas
- Boolean indexing and conditional logic
- Descriptive analysis
- Data visualization with Matplotlib
- Analytical reasoning

## 8. Future Improvements

- Analyze content distribution over time.
- Explore geographical distribution of Netflix content.
- Compare movie and TV show characteristics.
- Develop more advanced visualizations.

---

**Author:** Farez Alibay  
**Project:** Python Data Analysis – Netflix