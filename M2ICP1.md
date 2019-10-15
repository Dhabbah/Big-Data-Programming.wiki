# Topic ICP 1 Module 2 (Using MapReduce on Spark/Python/Scala) 
# Students Information

# Introduction
This wiki explains what I have implemented for ICP-1 Module 2. It is about using MapReduce by Spark and Scala.

# Tasks
I was given two tasks:
- ***The first task is:*** Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

- ***The second task is:*** Take any input of your interest and perform secondary sorting on it.

# Features
1- Install Java
2- INstall Python and use pip to install pyspark.
3- Install spark.
2- Install Intellij and its plugins Scala.
3- sbt built.

# Input
Transformations and Actions  are two types in spark RDD operations. For instance, In the wordcount source code, there are already a few transformations, such as map and flatmap.

The simple MapReduce code given for wordcount is below
```sh
 import org.apache.spark._

object WordCount {
    def main(args: Array[String]) {

      System.setProperty("hadoop.home.dir","C:\\winutils" )
      //val inputFile = args(0)
      //val outputFile = args(1)
      val conf = new SparkConf().setAppName("wordCount").setMaster("local[*]")
      // Create a Scala Spark Context.
      val sc = new SparkContext(conf)
      // Load our input data.
      //val input =  sc.textFile(inputFile)
      val input = sc.textFile("sample.txt")
      // Split up into words.
      val words = input.flatMap(line => line.split(" "))
      // Transform into word and count.
      val counts = words.map(word => (word, 1)).reduceByKey{case (x, y) => x + y}
      // Save the word count back out to a text file, causing evaluation.
      counts.saveAsTextFile("output/output1")
    }
}
```

## Task 1

Performing the below Transformations - Filter, SortByKey and groupby.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP1/Documentation/1-1.PNG)

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP1/Documentation/1-2.PNG)

## Task 2

Performing the partitioning of the map values which will do group by with comparing the common values as a KEY and the tuple values will be taken as VAlUES

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP1/Documentation/2.PNG)


# Output
1- Here is the output for the first task

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP1/Documentation/o1-1.PNG)


![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP1/Documentation/o1-2.PNG)

2- The output for second task

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP1/Documentation/o2.PNG)

# Limitations: 
- No limitations.

# References
1. https://umkc.app.box.com/s/07v0ylq7x7m7lito2dpwvlbpropeg5v1
2. https://umkc.box.com/s/ujksg7hnkoz6yg5oxdqy0z5dp83fjbwp
3. https://umkc.box.com/s/979ogyjq620nsltt6uq4o814rbhrjvd4
4. https://stackoverflow.com/questions/31424396/how-does-hashpartitioner-work