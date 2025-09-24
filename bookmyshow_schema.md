# Bookmyshow Database Schema Design

## Entities and Attributes

### Theatre
- **theatre_id** (INT, Primary Key)
- **name** (VARCHAR(255), Not Null)
- **location** (VARCHAR(255), Not Null)
- **city** (VARCHAR(100), Not Null)

### Movie
- **movie_id** (INT, Primary Key)
- **title** (VARCHAR(255), Not Null)
- **genre** (VARCHAR(100), Not Null)
- **duration** (INT, Not Null) - in minutes

### Shows
- **show_id** (INT, Primary Key)
- **theatre_id** (INT, Foreign Key)
- **movie_id** (INT, Foreign Key)
- **show_date** (DATE, Not Null)
- **show_time** (TIME, Not Null)

## Normalization Verification
- **1NF**: All attributes contain atomic values with no repeating groups
- **2NF**: No partial dependencies (all non-key attributes depend on entire primary key)
- **3NF**: No transitive dependencies (non-key attributes don't depend on other non-key attributes)
- **BCNF**: Every determinant is a candidate key

## SQL Queries for Table Creation

```sql
CREATE TABLE Theatre (
    theatre_id INT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    location VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL
);

CREATE TABLE Movie (
    movie_id INT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    genre VARCHAR(100) NOT NULL,
    duration INT NOT NULL
);

CREATE TABLE Shows (
    show_id INT PRIMARY KEY,
    theatre_id INT NOT NULL,
    movie_id INT NOT NULL,
    show_date DATE NOT NULL,
    show_time TIME NOT NULL,
    FOREIGN KEY (theatre_id) REFERENCES Theatre(theatre_id),
    FOREIGN KEY (movie_id) REFERENCES Movie(movie_id)
);
```

## Sample Data Entries

```sql
-- Theatre data
INSERT INTO Theatre (theatre_id, name, location, city) VALUES
(1, 'PVR Cinemas', 'MG Road', 'Bangalore'),
(2, 'INOX', 'Cunningham Road', 'Bangalore'),
(3, 'Cinepolis', 'Andheri', 'Mumbai'),
(4, 'PVR Select Citywalk', 'Saket', 'Delhi'),
(5, 'Miraj Cinemas', 'Connaught Place', 'Delhi');

-- Movie data
INSERT INTO Movie (movie_id, title, genre, duration) VALUES
(1, 'Avengers: Endgame', 'Action', 181),
(2, 'Iron Man', 'Action', 126),
(3, 'Thor: Ragnarok', 'Action', 130),
(4, 'Spider-Man: Homecoming', 'Action', 133),
(5, 'Black Panther', 'Action', 134),
(6, 'Captain America: Civil War', 'Action', 149);

-- Shows data
INSERT INTO Shows (show_id, theatre_id, movie_id, show_date, show_time) VALUES
(1, 1, 1, '2023-10-01', '10:00:00'),
(2, 1, 1, '2023-10-01', '13:30:00'),
(3, 1, 2, '2023-10-01', '16:00:00'),
(4, 2, 3, '2023-10-01', '11:00:00'),
(5, 3, 4, '2023-10-01', '12:00:00'),
(6, 4, 5, '2023-10-01', '14:00:00'),
(7, 3, 5, '2023-10-01', '16:30:00'),
(8, 4, 6, '2023-10-01', '18:00:00'),
(9, 5, 4, '2023-10-02', '09:00:00'),
(10, 5, 6, '2023-10-02', '11:30:00');
```

## Query: Shows on Given Date at Given Theatre

```sql
SELECT m.title, s.show_time
FROM Shows s
JOIN Movie m ON s.movie_id = m.movie_id
WHERE s.theatre_id = 1 AND s.show_date = '2023-10-01'
ORDER BY s.show_time ASC;
```

This query returns all movie titles and their show timings in chronological order for theatre ID 1 on October 1, 2023.


## Query: Get all theatres and show timings for a specific movie (by title)

``` sql
SELECT 
    m.title AS Movie_Title,
    t.name AS Theatre_Name,
    t.location,
    t.city,
    s.show_date,
    s.show_time
FROM 
    Shows s
JOIN 
    Movie m ON s.movie_id = m.movie_id
JOIN 
    Theatre t ON s.theatre_id = t.theatre_id
WHERE 
    m.title = 'Avengers: Endgame'
ORDER BY 
    s.show_date, s.show_time;
```

This will return all theatres and show timings for a specific movie (by title).



## Query to List All Tables

```sql
-- Retrieve all data from the Theatre table
SELECT * 
FROM Theatre;

-- Retrieve all data from the Movie table
SELECT * 
FROM Movie;

-- Retrieve all data from the Shows table
SELECT * 
FROM Shows;

-- Get a list of movie titles and their corresponding show times 
-- for a specific theatre (ID = 1) on October 1st, 2023
SELECT 
    mv.title AS Movie_Title,
    sh.show_time AS Show_Time
FROM 
    Shows sh
INNER JOIN 
    Movie mv ON sh.movie_id = mv.movie_id
WHERE 
    sh.theatre_id = 1
    AND sh.show_date = '2023-10-01'
ORDER BY 
    sh.show_time ASC;
```

This query displays all tables in the current database.
