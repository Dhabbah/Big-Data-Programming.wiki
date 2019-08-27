# Topic ICP 2 (Using MapReduce to count words) 
# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 14 | kmdk2t@mail.umkc.edu |

# Introduction
This wiki explains what I have implemented for ICP-2 Big Data Programming. MapReduce is used for this ICP.

# Task
I was given two tasks:
- ***The first task is:*** Counting the frequency of words in the given input with MapReduce algorithm
- ***The second task is:*** Counting the frequency of words in the given text file that starts with the letter ‘a’
using the following text file: https://umkc.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c


# Features: Hadoop, HDFS, MapReduce, Cloudera, and java is used in Eclipse.

# Input
In order to use MapReduce function through the source code provided. I used Eclipse to export my jar. file. This source code had two main classes. Mapper, which maps the given data, and Reducer, which do the shuffling, sorting and reducing. 

***The mapper function looks like this***

```sh

```
***The reducer function looks like this***

```sh

```
For task two, I have only modified the mapper, and it looks like this
***Note:*** I played around with it by adding some letters like printing words that start with ***"ac"***. Therefore, I have an output for it.
```sh

```
***Note:*** full source code is available in ICP2 source directory

# Output
1- Here is the output for the wordcount
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP2/Documentation/output.JPG)

2- The output for listing words start with the letter "a" is below
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP2/Documentation/output1.JPG)

3- More output
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP2/Documentation/output3.JPG)


# Limitations: 
- I was not able to modify the reduce function, which deals with numbers, to list words that start with the letter "a" instead I have done it on the mapper.

# References
1. https://www.dezyre.com/hadoop-tutorial/hadoop-mapreduce-wordcount-tutorial
2. https://umkc.box.com/s/r4jtmjnoip7g0q8tzyqb2naa78u50t3c
3. https://stackoverflow.com/questions/28255457/map-reduce-count-of-words-starting-with-the-letter-a-z 