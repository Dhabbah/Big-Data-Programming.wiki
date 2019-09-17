# Topic ICP 4 (Using Hive to Perform some Queries) 

# Introduction
This wiki explains what I have implemented for ICP-4 Big Data Programming. Hive, a data warehouse software built on top of Apache Hadoop for storing structured data and doing queries on them, is used in this ICP.

## Tasks

- Create a Hive Table and Perform Queries for Use Case based on [Petrol Data](https://umkc.app.box.com/s/7umnwj8u6rhtmegrqg13vgf1qs4qdtw0). 
- Create a Hive Table and Perform Queries for Use Case based on [Olympics Data](https://umkc.box.com/s/f918eea7k6mw6h7qiwj4b8im97c6hy84). 
- Create Hive Tables and Perform Queries for Use Case based on[ Movielens dataset](https://umkc.app.box.com/s/m3i7oabkj00boxuiskv5d4aoklh85w3x) which has 3 datasets as ***movies***, ***users*** and ***ratings***.

# Configurations
- Install Virtual Box.
- Install and open Cloudera in VM.
- Hive is already installed in Cloudera just type "hive" in the command line to start using it.

# Features: 
- Hadoop, HDFS, MapReduce, Cloudera, and Hive.

# Input/Output

## Task 1
1. Creation of Table in Hive and Loading of data.
```sh
$ create table petrol (distributer_id STRING, distributer_name STRING, amt_IN STRING, amy_OUT STRING, vol_IN INT, vol_OUT INT, year INT) row format delimited fields terminated by "," stored as textfile;

$ load data local inpath "/home/cloudera/Desktop/ICP4/input/petrol.txt" into table petrol;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task1.JPG)

2. In real life what is the total amount of petrol in volume sold by every distributor?
```sh
$ SELECT distributer_name, SUM(vol_OUT) FROM petrol GROUP BY distributer_name;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task1-2.JPG)

3. Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
```sh
$ SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT desc limit 10;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task1-3.JPG)
4. Find real-life 10 distributor name who sold petrol in the least amount.
```sh
$ SELECT distributer_id, vol_OUT FROM petrol order by vol_OUT limit 10;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task1-4.JPG)

5. The constraint to this query is the difference between volumeIN and volumeOuT is illegal in real life if greater than 500. As we see all distributors are receiving patrols on every next cycle.
List all distributors who have this difference, along with the year and the difference which they have in that year.

```sh
$ SELECT year, distributer_name, (vol_IN-vol_OUT) FROM petrol where (vol_IN-vol_OUT)>500 ORDER BY distributer_name;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task1-5n.JPG)
## Task 2
1. Creation of Table in Hive and Loading of data.
```sh
$ create table olympic(athelete STRING,age INT,country STRING,year STRING,closing STRING,sport STRING,gold INT,silver INT,bronze INT,total INT) row format delimited fields terminated by "\t" stored as textfile;

$ load data local inpath "/home/cloudera/Desktop/ICP4/input/olympic_data.csv" into table olympic
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task2-1.JPG)

2. Using the dataset to list the total number of medals won by each country in swimming
```sh
$ select country, SUM(total) from olympic where sport = "Swimming" GROUP BY country;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task2-2.JPG)

3. Display real-life number of medals India won year wise.
```sh
$ select year, SUM(total) from olympic where country = "India" GROUP BY year; 
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task2-3.JPG)

4. Find the total number of medals each country won display the name along with total medals.
```sh
$ select country, SUM(total) from olympic GROUP BY country
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task2-4.JPG)

5. Find the real-life number of gold medals each country won.
```sh
$ select country, SUM(gold) from olympic GROUP BY country;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task2-5.JPG)
6. Which country got medals for Shooting, year-wise classification
```sh
$ select country, year, SUM(total) from olympic where sport = "Shooting" GROUP BY year
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task2-6.JPG)
## Task 3
1. Create 3 tables called movies, ratings, and users. Load the data into the tables.
```sh
$ create table movies (movie_Id INT, title STRING, genres STRING) row format delimited fields terminated by "," stored as textfile;

$ load data local inpath "/home/cloudera/Desktop/ICP4/input/movies.csv" into table movies;

$ create table ratings (user_Id INT, movie_Id INT, rating FLOAT, timestamp INT) row format delimited fields terminated by "," stored as textfile;

$ load data local inpath "/home/cloudera/Desktop/ICP4/input/ratings.csv" into table ratings;


$ create table users (user_Id INT, gender STRING) row format delimited fields terminated by "," stored as textfile;

$ load data local inpath "/home/cloudera/Desktop/ICP4/input/users.txt" into table users;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task3.JPG)
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task3-1.JPG)

2. ***For movies table:*** List all movies with a genre of movie is “Action” and “Drama”
```sh
$ select title FROM movies where genres = "Action|Drama";
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task3-2.JPG)

3. ***For Ratings table:*** List movie ids of all movies with a rating equal to 5.
```sh
$ select movie_Id FROM ratings WHERE rating = "5";
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task3-3.JPG)

4. Find top 11 average rated "Action" movies with descending order of rating.
```sh
$ select m.movie_Id, m.title, AVG(r.rating) avg_rating FROM movies as m JOIN ratings as r ON(m.movie_Id = r.movie_Id) where m.genres = "Action" GROUP BY m.movie_Id,  m.title ORDER BY avg_rating DESC limit 11;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task3-4-0.JPG)
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP4/Documentation/Task3-4.JPG)
---

# Limitations: 
- No limitations.

# References
1. https://mapr.com/products/apache-hive/
2. https://data-flair.training/blogs/hive-join/
3. https://www.guru99.com/hive-queries-implementation.html
4. https://www.geeksforgeeks.org/sql-order-by/
5. https://www.ukdataservice.ac.uk/media/604456/hiveworkshoppractical.pdf
6. http://www.slideshare.net/cloudera/hw09-hadoop-development-at-facebook-hive-and-hdfs
7. https://www.w3schools.com/sql/sql_orderby.asp
