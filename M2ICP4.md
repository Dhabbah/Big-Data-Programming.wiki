# Topic ICP 4 Module 2 (Spark Streaming and Data Analysis) 

# Introduction
This wiki shows what I have implemented for ICP-4 Module 2. 

# Tasks

## Part 1: Spark Streaming Using Log File Generator
Spark Streaming using log file generator: Use the instructions in the [slides](https://umkc.app.box.com/s/0qcfgtw66bfgpjkcd1i9k40buh6z1u5w)

## Part 2: Spark Streaming For TCP Socket
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

## Bonus: Spark Streaming for Character Frequency Using TCP Socket

**Note**: Ignore the case-sensitivity. Assume all the words are in lower case.

# Features
Python, Spark, pyspark

# Configurations
Install Netcat to environment variables.

# Input
## Part 1
**First**:
To run the file.py to generate the files from the given content file.

```sh
$ python file.py
```
This command will allow reading the **lorem.txt** that has the content. Then it will save it into 30 divided files.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP4/Documentation/Task1/1.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP4/Documentation/Task1/3.PNG)

At the same time, I run the streaming file using python.
```sh
$ python streaming.py
```

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP4/Documentation/Task1/2.PNG)


## Part 2

**First**: I run the Netcat tool from the power shell 

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP4/Documentation/Task2/1.PNG)

**Then** at the same time, I run the NetworkWordCount using python.

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP4/Documentation/Task2/2.PNG)

## Bonus

while running the Netcat tool, I run the script for the Streaming to get the Character Frequency

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP4/Documentation/Bouns/2.PNG)

# Limitations: 
- No limitations.

# References
1. https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html
2. https://www.cloudera.com/tutorials/introduction-to-spark-streaming/.html
3. https://spark.apache.org/docs/latest/streaming-programming-guide.html
4. https://stackoverflow.com/questions/40015416/spark-unable-to-load-native-hadoop-library-for-your-platform
