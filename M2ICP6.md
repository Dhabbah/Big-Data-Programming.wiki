# Topic ICP 6 Module 2 (Spark GraphX and Graph Analysis) 

| Spark| Python | GraphX |
| :------: | :------: | :------: | 
| ![image1](https://upload.wikimedia.org/wikipedia/en/thumb/2/29/Apache_Spark_Logo.svg/1200px-Apache_Spark_Logo.svg.png) | ![image1](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png) | ![image1](https://spark.apache.org/docs/latest/img/graphx_logo.png) | 

# Introduction
This ICP aims to utilize GraphX and do Graph analysis using Python. GraphX is Apache Spark's API for graphs and graph-parallel computation. It is based upon RDDs and Spark DataFranes. I used Pyspark to implement it in python. To implement this, I installed graphframes by using pip install graphframes.

# Tasks

**Part 1:** Import the dataset as a CSV file and create data frames directly on import than create a graph out of the data frame created. 

**Part 2:** Triangle Count

**Part 3:** Find Shortest Paths w.r.t. Landmarks

**Part 4:** Apply Page Rank algorithm on the dataset

**Part 5:** Save graphs generated to a file

# Bonus

**Part 1:** Apply Label Propagation Algorithm

**Part 2:** Apply BFS algorithm

# Features
Spark, Python, pyspark

# Configurations
Install GraphFrame.

# Input
**First**, I imported the libraries, which were significant for this ICP.
```sh
#importing the libraries
from pyspark import SparkContext, SQLContext
from graphframes import *
sc = SparkContext.getOrCreate()
sc.addPyFile('C:\spark-2.4.4-bin-hadoop2.7\jars\graphframes-0.7.0-spark2.4-s_2.11.jar')
sqlcontext=SQLContext(sc)
```
![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/i.PNG)


**Part 1:** Import the dataset as a CSV file and create data frames directly on import than create a graph out of the data frame created. 

```sh 
StationDataset = sqlcontext.read.format("csv").option("header", "true").csv('D:/Datasets/201508_station_data.csv').withColumnRenamed("name","id").select("id").distinct()

TripDataset = sqlcontext.read.format("csv").option("header", "true").csv('D:/Datasets/201508_trip_data.csv').withColumnRenamed("Start Station","src").withColumnRenamed("End Station","dst").select("src","dst").groupBy("src","dst").count()
```

What I have done is that I loaded the two datasets and changed some features. 
- I renamed **name** to **id** in the station dataset.
- I renamed **Start Station** to **src**, and **End Station** to **dst**

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/r.PNG?raw=true)

**Creating the graph**

I used GraphFrame to create the vertexes and edges.

```sh
Data = GraphFrame(StationDataset, TripDataset)
```
![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/q1.PNG)

## output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/o1.PNG)

**Part 2:** Triangle Count

This algorithm is straightforward. It computes the number of triangles passing through each vertex.

```sh
Data.triangleCount().show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/q2.PNG)

## output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/o2.PNG)

**Part 3:** Find Shortest Paths w.r.t. Landmarks

To find the shortest paths, I used shortestPaths and landmarks to determine the locations.

```sh
Data.shortestPaths(landmarks=["Japantown", "MLK Library"]).show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/q3.PNG)

## output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/o3.PNG)

**Part 4:** Apply Page Rank algorithm on the dataset

PageRank (PR) is an algorithm used by Google Search to rank websites in their search engine results. It works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.

```sh
results = Data.pageRank(resetProbability=0.15, tol=0.01)
results.vertices.select("id", "pagerank").show()
results.edges.select("src", "dst", "weight").show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/q4.PNG)
![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/q4p2.PNG)

## output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/o4.PNG)
![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/o4p2.PNG)

**Part 5:** Save graphs generated to a file

To save the graph, I saved the vertices and edges by using write.parquet.

```sh 
Data.vertices.write.parquet('vertices')
Data.edges.write.parquet('edges')
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/q5.PNG)

## Bonus

**Part 1:** Triangle Count

Triangle counting computes the number of triangles passing through each vertex.

```sh
result = Data.labelPropagation(maxIter=5)
result.select("id", "label").show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/b1.PNG)

## output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/bo1.PNG)


**Part 2:** Apply BFS algorithm

Breadth-first search (BFS) finds the shortest path(s) from one vertex or **a set of vertices** to another vertex or **a set of vertices).

```sh
paths = Data.bfs("id = 'Spear at Folsom'", "id = 'Golden Gate at Polk'")
paths.show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/b2.PNG)

## output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP6/Documentation/bo2.PNG)


# Limitations: 
- Somehow, it is taking too long to have the output; other than that, there are no limitations.

# References
1. https://spark-packages.org/package/graphframes/graphframes
2. https://stackoverflow.com/questions/41102670/sbt-in-apache-spark-graph-frames
3. https://stackoverflow.com/questions/30248221/removing-duplicates-from-rows-based-on-specific-columns-in-an-rdd-spark-datafram
4. https://stackoverflow.com/questions/14190798/how-to-select-a-column-name-with-a-space-in-mysql
5. https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html
6. https://stackoverflow.com/questions/32799595/how-to-merge-two-columns-of-a-dataframe-in-spark-into-one-2-tuple
7. https://stackoverflow.com/questions/22739841/mysql-combine-two-columns-into-one-column/22739860
8. https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html
9. https://docs.databricks.com/_static/notebooks/graph-analysis-graphframes.html

