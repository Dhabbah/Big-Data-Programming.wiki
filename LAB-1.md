# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 6 | kmdk2t@mail.umkc.edu |
| Awais Ahmad Khan| 14 | aakpmd@mail.umkc.edu |
| Shah Rukh Rukh Khan | 15 | srkhvx@mail.umkc.edu |

| Haddop| Hive | Solr|
| :------: | :------: | :------: |
| ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/logo/hadoop-logo.png) | ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/logo/1200px-Apache_Hive_logo.svg.png) | ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/logo/1200px-Apache_Solr_Logo.svg.png) |

# Introduction
This lab aims to utilize big-data tools, such as ***MapReduce***, ***Hive***, and ***Solr***, to analyze and visualize the data provided. Our lab has three phases. In the first phase, we will have the MapReduce program to find common friends between each other. In Phase 2, we will use the same tool for analyzing YouTube data.
Consequently, we are going to use Hadoop to implement MapReduce, and Hue to display the result. In the third phase, we will have a dataset called ***name***, and we will create a table and collection to implements quires on it through ***Hive*** and ***Solr***. In this project, we are going to use Cloudera as our environment and Java for the MapReduce function.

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
At this point, we are done with the first person. The same concept is approached for the rest.

## Workflow
The below image explains the MapReduce workflow function.

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB/Documentation/logo/MapReduce.JPG)

- ***First:*** get the input file to the Hadoop file system and run the MapReduce tool on it.
- ***Second:*** Split every line from the file so that the map step does its function.
- ***Third:*** run the map step to let every person visit his or her friends.
- ***Fourth:*** shuffle and sort the output from the map, which means we are going to have the user's friends.
- ***Finally:*** run the reduce function to get the common friends.

### Implementing and utilizing MapReduce.

The below code snippet is about the map function, where taking the input data and mapping it to key and value is occurred.

![MapFFriendClass](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/Task1/MapFFriendClass.JPG)

The second code snippet is doing the reducing function to shuffle and sort the data that received as key and value.

![ReduceFFriendClass](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/Task1/ReduceFFriendClass.JPG)

Finally, the rest is just the main class to set up the classes, and input and output paths.

![MainClass](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/Task1/MainClass.JPG)

## Input/Output  (Using the Hue tool to display the input and output data)

This is how the data looks in The Hadoop file system using the Hue tool.
![input](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/Task1/input.JPG)

Here is how it looks after running the MapReduce on the data.
![input](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/Task1/running.JPG)

The output below shows the common friends.

![input](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB/Documentation/Task1/output.JPG)


## Dataset
You can find the dataset used in this phase [here](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB/Source/Dataset/Task1/CFriends.txt).

## Evaluation

Using this tool to find common friends is functional and efficient.

## Conclusion

This phase aims to use the MapReduce tool to run the map and reduce functions in order to find common friends and visualize the result by using Hue.  First, we put the data into the Hadoop file system. Then we run the MapReduce tools using Hadoop. After that, we display the result on Hue.

# Phase 2
## Objective
## Approach
## Workflow
## Input/Output
## Dataset
## Evaluation
## Conclusion

# Phase 3
## Objective
## Approach
## Workflow
## Input/Output
## Dataset
## Evaluation
## Conclusion

# Team Contribution:

- Task 1 was done by Khalid Dhabbah (6) ( program and implementation)-100%

- Task 2 was done by Shah Rukh Rukh Khan (15) ( program and implementation)-100%

- Task 3 was done by Awais Ahmad Khan (14) ( Queries for the hive, solr and implementation)-100%

- Diagram for Task 1 was done by Khalid Dhabbah (6)-100%

- Diagram for Task 2 was done by Shah Rukh Rukh Khan (15)-100%

- Github Wiki was done by 

- The video was done by 

- The report was done by 

# Reference
[1]. MapReduce Algorithm Example, https://www.journaldev.com/8848/mapreduce-algorithm-example.

[2]. MapReduce (Finding Friends), http://stevekrenzel.com/finding-friends-with-mapreduce.

[3]. MapReduce Tutorial–Learn to implement Hadoop WordCount Example, https://www.dezyre.com/hadoop-tutorial/hadoop-mapreduce-wordcount-tutorial.

[4]. Class StringTokenizer, https://docs.oracle.com/javase/7/docs/api/java/util/StringTokenizer.html.

[5]. 