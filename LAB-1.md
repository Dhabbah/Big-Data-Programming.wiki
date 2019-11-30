# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 6 | kmdk2t@mail.umkc.edu |
| Awais Ahmad Khan| 14 | aakpmd@mail.umkc.edu |
| Shah Rukh Rukh Khan | 15 | srkhvx@mail.umkc.edu |

| Haddop| Hive | Solr|
| :------: | :------: | :------: |
| ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/logo/hadoop-logo.png) | ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/logo/1200px-Apache_Hive_logo.svg.png) | ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/logo/1200px-Apache_Solr_Logo.svg.png) |

# Introduction
This lab aims to utilize big-data tools, such as ***MapReduce***, ***Hive***, and ***Solr***, to analyze and visualize the data provided. Our lab has three phases. In the first phase, we will have the MapReduce program to find common friends with each other. In Phase 2, we will use the same tool for analyzing YouTube data.
Consequently, we are going to use Hadoop to implement MapReduce, and Hue to display the result. In the third phase, we will have a dataset called ***name***, and we will create a table and collection to implements quires on it through ***Hive*** and ***Solr***. In this project, we used Cloudera as our environment and Java for the MapReduce function.

# Phase 1
## Objective
- Understand how common friends feature works.
- Implement and run the MapReduce function.
- Use Hue to display the output.

## Approach
### Understanding the familiar friends' feature
Let suppose we have five users called A, B, C, D, and E, which we are going to call each one of them as a person. Each person has many friends; for instance:
~~~!
A -> B C D
B -> A C D E
C -> A B D E
D -> A B C E
E -> B C D
~~~
- ***Step 1:*** Take the first person. Now, if the person "A" visited his or her friends, it would generate a key for that.
~~~!
# This means the person "A" visited "B," "C," and "D."
( A B )
( A C )
( A D )
~~~
- ***Step 2:*** Take their friends and add them. For example, if the key is ( A B ) , this means The person ***A***'s and ***B***'s friends are gathered.
~~~!
( A B ) -> ( B C D, A C D E )
( A C ) -> ( B C D, A B D E )
( A D ) -> ( B C D, A B C E )
~~~
- ***Step 3:*** Keep the repeated once.
~~~!
( A B ) -> ( C D )
( A C ) -> ( B D )
( A D ) -> ( B C )
~~~
We are done with the first person at this point. The same concept is approached for the rest.

## Workflow
The below image explains the MapReduce workflow function.

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB1/Documentation/logo/MapReduce.JPG)

- ***First:*** get the input file to the Hadoop file system and run the MapReduce tool on it.
- ***Second:*** Split every line from the file so that the map step does its function.
- ***Third:*** run the map step to let every person visit his or her friends.
- ***Fourth:*** shuffle and sort the output from the map, which means we are going to have the user's friends.
- ***Finally:*** run the reduce function to get the common friends.

### Implementing and utilizing MapReduce.

The below code snippet is about the map function, where taking the input data and mapping it to key and value is occurred.

![MapFFriendClass](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task1/MapFFriendClass.JPG)

The second code snippet is doing the reducing function to shuffle and sort the data that received as key and value.

![ReduceFFriendClass](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task1/ReduceFFriendClass.JPG)

Finally, the rest is just the main class to set up the classes, and input and output paths.

![MainClass](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task1/MainClass.JPG)

## Input/Output  (Using the Hue tool to display the input and output data)

This is how the data looks in The Hadoop file system using the Hue tool.
![input](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task1/input.JPG)

After Running the MapReduce on the data, it is going to look like this.
![input](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task1/running.JPG)

The output below shows the common friends.

![input](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task1/output.JPG)


## Dataset
You can find the dataset used in this phase [here](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB1/Source/Dataset/Task1/CFriends.txt).

## Evaluation

Using this tool to find common friends is functional and efficient.

## Conclusion

This phase aims to use the MapReduce tool to run the map and reduce functions in order to find common friends and visualize the result by using Hue.  First, we put the data into the Hadoop file system. Then we run the MapReduce tools using Hadoop. After that, we display the result on Hue.

# Phase 2
For phase two, we almost have a similar objective and approach as phase 1. However, the dataset we used is different, which is a Youtube dataset.
The main objectives (***tasks***) are:
- Getting the top five categories and the maximum number of videos uploaded with it.
- Display the top ten rated videos on Youtube. 

## Workflow
Both tasks almost have the same diagram below.
![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/workflow.jpg)

## Input/Output
- ***First task:*** Getting the top five categories.

### Step 1: Download Youtube dataset.
![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s1.png)
### Step 2: Copy the data into HDFS.
- First, creating the directory by using the following command:
```sh
$ HDFS DFS -MKDIR /usr/mine/youtube
 ```
- Putting the data into HDFS:
```sh
$ HDFS DFS -PUT youtubedata.txt /usr/mine/youtube
 ```

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s2.png)

### Step 3: Run out jar file.
```sh
$ HADOOP JAR top5.jar categories /usr/mine/youtube/youtubedata.txt /output
 ```

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s3.png)

### Step 4: Using Hue to visualize the data.

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s4.png)

### Step 5: Getting the top five categories.
```sh
$ HDFS DFS -CAT /usr/mine/youtube/output/part-r-00000 |sort -n -k2 -r | head  -n5
 ```

- Here sort ***–n –k2 –r | head –n5*** gets you the top 5 categories by going through the file that we just created using the map-reduce.
- ***Sort*** simply sorts the data
- ***–n*** is used for sorting numerically
- ***–k2*** is used to indicate second column
- ***–r*** is for recursively performing operation till EOF
- ***head –n5*** is here to get the first five values

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s5.png)

## Complete MAP and REDUCE Code is below:
### The Mapper

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s6.png)

### The Reducer
![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s7.png)

- ***Second Task***
### Step 1: The dataset is already Downloaded; we just run the new Jar file, ***toprated.jar***, on our youtubedata.txt file by using the below command.
```sh
$ HADOOP JAR toprating.jar rating /usr/mine/youtube/youtubedata.txt /usr/mine/youtube/output10
 ```
![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s8.png)

### Step 2: Visualizing the data in Hue.

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s9.png)

### Step 3: Getting our top ten most rated videos.
```sh
$ HDFS DFS -CAT /usr/mine/youtube/output10/part-r-00000 | sort -n -k2 -r | head n10
 ```
- Here sort ***–n –k2 –r | head –n10*** gets you the top 10 rated videos by going through the file that we just created using the map-reduce.
- ***Sort*** simply sorts the data
- ***–n*** is used for sorting numerically
- ***–k2*** is used to indicate second column
- ***–r*** is for recursively performing operation till EOF
- ***head –n10*** is here to get the first ten values

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s10.png)

## Complete MAP and REDUCE Code is below:
### The Mapper

![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s11.png)

### The Reducer
![Youtube](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task2/s12.png)


## Dataset
The dataset used for the Youtube phase is [https://umkc.app.box.com/s/69u5uxkf8v703cqco7tik453izhfg2gu](here)
# Phase 3
## Objective
### For Hive
- Understand how Hive works.
- Create tables in order to use the dataset provided [here](https://www.kaggle.com/claudiodavi/superhero-set/data).
- Implement quires on this dataset and use the built-in functions.

### For Solr
- Create a collection in Solr so that we can use it for our dataset.
- Implement quires on the same dataset

## Approach
### Hive
There are two CSV files used in this dataset. One contains information about the superheroes.
The second file contains the details of the powers these superheroes have. Both the data have one column named ***name*** in common on which we can apply the join on them.
For hive queries, we have created two tables by the name of ***hero_info *** and ***hero_power***.

![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/1.jpg)

![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/1.jpg)

## Input/Output
- The queries performed in the ***hive*** are as follows.
1. Aggregation Functions
The query and the result of it are as follows.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q1-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q1-2.jpg)

2. Average of Alignment (good/bad) with respect to Gender.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q2-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q2-2.jpg)

3. Analysis of whether SuperHeroes with No Hair are male or female.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q3-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q3-2.jpg)

4. Counting of Male and Female super Heroes.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q4-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q4-2.jpg)

5. Names of superheroes starting from 'A' with respect to the publisher.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q5-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q5-2.jpg)

6. Marvel and DC superheroes who can fly.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q6-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q6-2.jpg)

7. Human superheroes in Marvel Comics and DC Comics.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q7-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q7-2.jpg)

8. Female superheroes with bad alignment who are powerful.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q8-1.jpg)

![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q8-2.jpg)

9. Have Multiple powers but are Cyborg.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q9-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q9-2.jpg)

10. Marvel superheroes with multiple powers.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q10-1.jpg)
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Hive/q10-2.jpg)


### Solr

The dataset of superheroes is used for the Solr tool to implement some quires. For this, we have created the instance and collection using the following commands:

~~~!
solrctl config –create hero_config predefinedTemplate –p immutable=falses
solrctl instancedir –generate $HOME/hero_config
solrctl collection –create Herlog -c hero_config
solrctl instancedir –generate /tmp/heroes
~~~

***Note:***  in order to edit the schema.xml file, we have used the following command.
~~~!
gedit /tmp/heroes/conf/shema.xml
~~~
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/SolrSchema.jpg)

## Input/Output
- The next queries were performed in the ***Solr*** tool.
1. Select all queries.
Select all the values in the Solr using:*:
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q1.jpg)
2. Solr select specific fields.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q2.jpg)
3. Selecting a range of weights
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q3.jpg)
4. Using boot Query to filter female superheroes having the human race.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q4.jpg)
5. Filter Female superheroes with race human or cyborg using ***proximity search***.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q5.jpg)
6. Female superheroes with bad alignment.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q6.jpg)
7. Male superheroes with good alignment having no hair.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q7.jpg)
8. Having multiple power (superpower) in ascending order.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q8.jpg)
9. Superheros names starting with "A".
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q9.jpg)
10. Wild card search.
![query](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/Task3/Solr/q10.jpg)

## Dataset
You can click on [Super Heroes Dataset](https://www.kaggle.com/claudiodavi/superhero-set/data) so that you can download it from Kaggle.

# Team Contribution:

- Task 1 was done by Khalid Dhabbah (6) ( program and implementation)-100%

- Task 2 was done by Shah Rukh Khan (15) ( program and implementation)-100%

- Task 3 was done by Awais Ahmad Khan (14) ( Queries for the hive, solr and implementation)-100%

- Diagram for Task 1 was done by Khalid Dhabbah (6)-100%

- Diagram for Task 2 was done by Shah Rukh Khan (15)-100%

- The schema file for Task 3 was done by Awais Ahmad Khan (14)-100%

- Github Wiki was done by Khalid Dhabbah (6)-100%

- The video was done by Shah Rukh Khan (15)-50% and Awais Ahmad Khan (14)-50%

- The report was done by Khalid Dhabbah (6)-33.33%, Awais Ahmad Khan (14)-33.33%, and Shah Rukh Khan (15)-33.33%

# Reference
[1]. MapReduce Algorithm Example, https://www.journaldev.com/8848/mapreduce-algorithm-example.

[2]. MapReduce (Finding Friends), http://stevekrenzel.com/finding-friends-with-mapreduce.

[3]. MapReduce Tutorial–Learn to implement Hadoop WordCount Example, https://www.dezyre.com/hadoop-tutorial/hadoop-mapreduce-wordcount-tutorial.

[4]. Class StringTokenizer, https://docs.oracle.com/javase/7/docs/api/java/util/StringTokenizer.html.

[5]. Lucene vs Solr, http://www.lucenetutorial.com/lucene-vs-solr.html

[6]. Managing Cloudera Search (solrctl Reference), https://www.cloudera.com/documentation/enterprise/5-14-x/topics/search_solrctl_ref.html

[7]. LAB ASSIGNMENT #1, https://umkc.app.box.com/s/3h8hbrkz15ju5sw8k9906hyxkvk54t68

[8]. [The Video for this lab](https://www.youtube.com/watch?v=rT0RVFQ_FWA&feature=youtu.be)

