# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Awais Ahmad Khan| 14 | aakpmd@mail.umkc.edu |
| Khalid Dhabbah | 6 | kmdk2t@mail.umkc.edu |
| Shah Rukh Khan | 15 | srkhvx@mail.umkc.edu |

| Apache Spark | Scala | MapReduce |
| :------: | :------: | :------: |
| ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/logo/1200px-Apache_Spark_Logo.svg.png) | ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/logo/scala-logo.jpg) | ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/logo/hadoop-logo.png) | 

# Introduction
The purpose of lab 2 is to utilize spark framework. This lab focuses on **MapReduce***, spark ***Data frames***, ***Graphx Task***, and ***Streaming Task***, to analyze the data provided. Our lab has four sections. First, we are going to perform the map and reduce functions to have common friends displayed. In section 2, we will use **data frame** to analyze **FIFA World Cup** datasets. In the third section, we will use Twitter streaming to implement the WordCount on it. In the last section, we will use a dataset called **Nashville-meetup** to implement the Spark Graphx task, and we will state the significance of using it. 
As a result, we will use IntelliJ to implement MapReduce on **Spark** as well as with task-2, and Scala is the language we are using whereas task-3 and task-4 were done by python. 

# Section 1: Common Friends
## Objective
- Use the same method we have implemented in lab 1, but on Spark.
- Implement the algorithm on the dataset provided.

## Approach
Using the same method we have followed in lab1 to implement it on **Spark** and a different dataset. 
We had used characters when we implemented lab-1, but for this lab, we are using numbers. Let us say we have five people, A, B, C, D, and E as mentioned in the task provided. The map function will create a key and value for each friend. Then the reducer will have common friends.

## Workflow
Here is the workflow for the map and reduce functions on mutual friends.

![MapReduce](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/raw/master/LAB1/Documentation/logo/MapReduce.JPG)

## Implementation 

This code takes the dataset and performs the MapReduce on Spark. It first does the dividing part and filters the length to two. Then it creates the keys and values. Second, it will pass them to the reducer part, where we do the shuffling and reducer to have the common friends.


![MapReduce](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task1/input.PNG)

## Output

Here are the files created after performing the algorithm.

![MapReduce](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task1/output1-1.PNG)

Here is an example of the output

![MapReduce](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task1/output1-2.PNG)

## Dataset
The dataset used in this section is [here](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Source/Dataset/Task1/facebook_combined.txt).

# Section 2: Using the data frame to analyze FIFA World Cup datasets.
## Objective
- Create a data frame for the dataset we have.
- Perform some queries on it.
- by using Spark RDD, implement five queries, and have the result compared on the Data frame.

## Approach

### part 1
In order to perform some queries, we first created the data frames.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/input1.PNG)

### Part 2

**Query 1:** Find who is the winner in the year of 2014 and 2010 in the WorldCup.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query1i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query1o.PNG)

**Query 2:** Show how many matches had Italy played and their qualfied teams order by year.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query2i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query2o.PNG)

**Query 3:** Find the second teams based on their matches played.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query3i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query3o.PNG)

**Query 4:** Show the records for the first and last year using Max and MIN in SQL.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query4i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query4o.PNG)

**Query 5:** Find how many times the cities hosted the world cup.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query5i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query5o.PNG)

**Query 6:** Show all the finals in 2014 and show their times, conditions, and attendance.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query6i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query6o.PNG)

**Query 7:** Find the number of all final matches.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query7i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query7o.PNG)

**Query 8:** Find how many matches that held in Parque Central stadium.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query8i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query8o.PNG)

**Query 9:** Find matches that Isidoro SOTA played.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query9i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query9o.PNG)

**Query 10:** Find the Team initials for players who have position C.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query10i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query10o.PNG)

**Query 11:** Find the stage of home teams by their years in order by the name.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query11i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/query11o.PNG)

**Aggregate functions**


![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/Aggregate1.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/Aggregate1o.PNG)

### Part 3: Using Spark RDD and data-frame to implement five queries.

First, we have created the RDD.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/RDD.PNG)

Then we implemented some queries on RDD and compared them to the data frames.

**Query 1:** Find who is the winner in the year of 2014 and 2010 in the WorldCup using RDD

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd1i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd1o.PNG)

**Query 2:** Show how many matches had Italy played and their qualfied teams order by year

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd2i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd2o.PNG)

**Query 3:** Display the information about Winner who their QualifiedTeams equal to 24.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd3i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd3o.PNG)

**Query 4:** Display the information that happened after 1950 where the Runners-Up is Netherlands.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd4i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd4o.PNG)

**Query 5:** Display the information about Runners-Up| who their GoalsScored more than 30.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd5i.PNG)

**Output**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task2/rdd5o.PNG)

# Section 3: Using Twitter streaming to implement the Word count.

## Objective
- Create an app on Twitter to have the credentials to allow us using twitter streaming.
- Using a socket to have a connection.
- Implement word count. 

## Approach

In order to access the twitter tweets, we have to create an API from twitter. For that, we have to create a twitter app that will generate four different credentials which are shown as follows.

- Access Token
- Access token Secret
- Consumer Key
- Consumer Token Secret

Getting these credentials allowed us to use the python library called **tweepy** for getting the live stream of tweets.

We have used TCP sockets for this. Once we started the connection, the program started looking for a connection to the client. Once the client is connected, then a connection is established and the socket element is sent to the tweepy function. 

![Image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task3/port%20connect.JPG)

The tweepy function has an inbuilt function **on_data** which gets the tweets in a JSON format. After getting the data only extract the “**text**” key as it contains the content of the key. Send this via TCP connection to our main file which performs the word count operation on it. Both the client and the server connected on a 9999 port number.

## Input

**First**, Below is the streaming code.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task3/Streaming.PNG)

**Second**, Tweepy is implemented as shown below. 

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task3/tweepy.PNG)

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task3/tweepy2.PNG)

## Output

The bellow images show some output from the twitter streaming 

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task3/tweet%20word%20count.JPG)

![Image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task3/tweet%20word%20count%202.JPG)


# Section 4: Spark Graphx Implementation.

## Objective

- Using the dataset in Dataframe.
- Creating the graph
- Finding the InDegrees, OutDegrees, and Motifs.
- Finding Page Rank.
- Stating the significance of Graphx

## Approach
We are using the GraphFrames AKA GraphX here to create graphs from our **Nashville-meetup** Dataset.
Just like any other task, we will first import our dataset by following the steps mentioned below:

1. Create Dataframe and import the dataset by running the below command.

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/i1.PNG)


2. We then create our graph using the following command!

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/i2.PNG)



3. Let us verify that our graph is working by finding the Indegree and outdegree

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/i3.PNG)


## Output

### InDegrees

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/1.jpg)

### OutDegrees

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/2.jpg)

4. We also found Motifs from one vertex

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/i4.PNG)


### Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/3.jpg)

5. Now let us find Page Rank of our dataset. Since running Page Rank for all of it is taking time, we ran it for just 2069 (one of the vertex).

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/i5.PNG)


### Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/Task4/4.png)


## Importance of GraphFrames on this Dataset:

The goal of using graphframes in a project is to unify graph-parallel and data-parallel computation in one system with a single composable API. The GraphX here enables users to view data both as graphs and as collections (i.e., RDDs) without data movement or duplication.

Our dataset is massive and using Pandas or any other regular operation, even using Excel here gets stuck but GraphX and Graphframes easily and smoothly manage the complex operations and viewing of the data and help with analytics.


# Evaluation
Using MapReduce on Spark to find common friends in section one is functional and efficient as well as working with  SparkContext, RDD, and data frames in section two. In the third task, we needed to have credentials to be able to receive the tweets, but it worked well after having it. For task-4, we were able to implement Graphx; it thus took so much time, as a result of that, we implement the task in 2069, but other than that it worked smoothly.

# Conclusion
This lab was divided into four sections. The first section aims to use the MapReduce algorithm on Spark to find common friends. First, we create SparkContext to read the dataset. Then we run the Mapper and reducer algorithm. After that, we display the result. In the second section, we have loaded the dataset into SparkContext, performed some queries, and do some comparison between RDD and Dataframes. We have created an app on twitter to have credentials in section three. Then we have created a socket to have a connection. Finally, we used tweepy to implement word count. Finally, we imported graphframes and pyspark in order to implement them, and we explained the importance of it.

# Team Contribution:

- Task 1 was done by Khalid Dhabbah (6)-100%

- Task 2 was done by Khalid Dhabbah (6)-100%

- Task 3 was done by Awais Ahmad Khan (14)-100%

- Task 4 was done by Shah Rukh Khan (15)-100%

- Github Wiki was done by Khalid Dhabbah (6)-100%

- The video was done by Awais Ahmad Khan (14)-33.33%, Khalid Dhabbah (6)-33.33%, and Shah Rukh Khan (15)-33.33%

- The report was done by Awais Ahmad Khan (14)-33.33%, Khalid Dhabbah (6)-33.33%, and Shah Rukh Khan (15)-33.33%

# Reference

[1]. MapReduce Algorithm Example, https://www.journaldev.com/8848/mapreduce-algorithm-example.

[2]. MapReduce (Finding Friends), http://stevekrenzel.com/finding-friends-with-mapreduce.

[3]. MapReduce Tutorial–Learn to implement Hadoop WordCount Example, https://www.dezyre.com/hadoop-tutorial/hadoop-mapreduce-wordcount-tutorial.

[4]. Spark SQL, DataFrames and Datasets Guide, https://spark.apache.org/docs/1.6.0/sql-programming-guide.html.

[5]. SQL Aggregate Functions, https://www.zentut.com/sql-tutorial/sql-aggregate-functions.

[6]. Use Case Discovery: Apache Spark Streaming with Twitter (and Python), https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/

[7]. [The video for this lab](https://drive.google.com/file/d/1V9sWB0JkiH_XoJ8jt7J-fW9qB0Hpssvs/view)

