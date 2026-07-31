# 📺 Netflix Data Analysis Using PostgreSQL

## 📌 Project Overview

This project analyzes the Netflix Movies and TV Shows dataset using PostgreSQL. It demonstrates SQL skills including data exploration, filtering, aggregation, ranking, string manipulation, and date functions to answer real-world business questions.

---

# 🛠️ Tools Used

* PostgreSQL
* pgAdmin 4
* SQL

---

# 📂 Dataset Information

### Table Creation

```sql
CREATE TABLE netflix (
    show_id VARCHAR(6),
    type VARCHAR(10),
    title VARCHAR(150),
    director VARCHAR(208),
    casts VARCHAR(1000),
    country VARCHAR(150),
    date_added VARCHAR(150),
    release_year INT,
    rating VARCHAR(10),
    duration VARCHAR(15),
    listed_in VARCHAR(100),
    description VARCHAR(250)
);
```

---

# 📊 Data Exploration

### Count Total Records

```sql
SELECT COUNT(*)
FROM netflix;
```

### View Sample Data

```sql
SELECT *
FROM netflix;
```

### View Distinct Content Types

```sql
SELECT DISTINCT type
FROM netflix;
```

---

# 📈 Business Questions & SQL Queries

## Q1. Count the Number of Movies vs TV Shows

```sql
SELECT type,
       COUNT(*) AS total_content
FROM netflix
GROUP BY type;
```

---

## Q2. Find the Most Common Rating for Movies and TV Shows

```sql
SELECT *
FROM (
    SELECT type,
           rating,
           COUNT(*) AS total,
           RANK() OVER(PARTITION BY type ORDER BY COUNT(*) DESC) AS rnk
    FROM netflix
    GROUP BY type, rating
) t
WHERE rnk = 1;
```

---

## Q3. List All Movies Released in 2020

```sql
SELECT *
FROM netflix
WHERE type = 'Movie'
AND release_year = 2020;
```

---

## Q4. Find the Top 5 Countries with the Most Content

```sql
SELECT country,
       COUNT(*) AS total_content
FROM netflix
WHERE country IS NOT NULL
GROUP BY country
ORDER BY total_content DESC
LIMIT 5;
```

---

## Q5. Identify the Longest TV Show

```sql
SELECT *
FROM netflix
WHERE type = 'TV Show'
ORDER BY SPLIT_PART(duration,' ',1)::INT DESC
LIMIT 1;
```

### Longest Movie

```sql
SELECT *
FROM netflix
WHERE type = 'Movie'
ORDER BY SPLIT_PART(duration,' ',1)::INT DESC
LIMIT 1;
```

---

## Q6. Find Content Added in the Last Five Years

```sql
SELECT *
FROM netflix
WHERE TO_DATE(date_added,'MONTH DD,YYYY')
>= CURRENT_DATE - INTERVAL '5 YEARS';
```

---

## Q7. Find All Content Directed by Rajiv Chilaka

```sql
SELECT *
FROM netflix
WHERE director = 'Rajiv Chilaka';
```

---

## Q8. List All TV Shows with More Than 5 Seasons

```sql
SELECT *,
       SPLIT_PART(duration,' ',1) AS seasons
FROM netflix
WHERE type = 'TV Show'
AND SPLIT_PART(duration,' ',1)::INT > 5;
```

---

## Q9. Count the Number of Titles in Each Genre

```sql
SELECT listed_in,
       COUNT(*) AS total_genre
FROM netflix
GROUP BY listed_in
ORDER BY total_genre DESC;
```

---

## Q10. Find the Average Release Year of Content Produced in India

```sql
SELECT country,
       ROUND(AVG(release_year),2) AS average_release_year
FROM netflix
WHERE country = 'India'
GROUP BY country;
```

---

## Q11. List All Documentary Movies

```sql
SELECT *
FROM netflix
WHERE type = 'Movie'
AND listed_in LIKE '%Documentaries%';
```

---

## Q12. Find Content Without a Director

```sql
SELECT *
FROM netflix
WHERE director IS NULL;
```

---

## Q13. Find Movies Featuring Salman Khan in the Last 10 Years

```sql
SELECT *
FROM netflix
WHERE type = 'Movie'
AND casts LIKE '%Salman Khan%'
AND release_year >= EXTRACT(YEAR FROM CURRENT_DATE) - 10;
```

---

## Q14. Find the Top 10 Cast Entries Appearing in Indian Movies

```sql
SELECT casts,
       COUNT(*) AS total_movies
FROM netflix
WHERE country LIKE '%India%'
GROUP BY casts
ORDER BY total_movies DESC
LIMIT 10;
```

---

## Q15. Categorize Content Based on Keywords "Kill" and "Violence"

```sql
SELECT
CASE
    WHEN description LIKE '%KILL%'
      OR description LIKE '%VIOLENCE%'
    THEN 'BAD'
    ELSE 'GOOD'
END AS category,
COUNT(*) AS total_content
FROM netflix
GROUP BY category;
```

---

# 💻 SQL Concepts Used

* CREATE TABLE
* SELECT
* WHERE
* GROUP BY
* ORDER BY
* LIMIT
* COUNT()
* AVG()
* CASE WHEN
* RANK() Window Function
* PARTITION BY
* SPLIT_PART()
* TO_DATE()
* CURRENT_DATE
* INTERVAL
* LIKE
* Aggregate Functions

---

# 📊 Key Insights

* Compared the number of Movies and TV Shows.
* Identified the most common content ratings.
* Found the top countries producing Netflix content.
* Identified the longest Movies and TV Shows.
* Analyzed recently added content.
* Retrieved titles directed by Rajiv Chilaka.
* Listed long-running TV Shows.
* Counted titles by genre.
* Calculated the average release year of Indian content.
* Retrieved Documentary Movies.
* Identified content without director information.
* Analyzed Salman Khan's movie appearances.
* Found the most frequent cast entries in Indian movies.
* Classified content into **GOOD** and **BAD** based on keywords in descriptions.

---

# 🎯 Conclusion

This project demonstrates practical SQL skills by analyzing a real-world Netflix dataset using PostgreSQL. It covers data exploration, filtering, aggregation, window functions, string manipulation, and date functions to generate meaningful business insights, making it an excellent portfolio project for beginners and intermediate SQL learners.
