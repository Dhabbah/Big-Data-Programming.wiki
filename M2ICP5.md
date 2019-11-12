# Topic ICP 5 Module 2 (Spark GraphX and Graph Analysis) 

# Introduction
This wiki shows what I have implemented for ICP-5 Module 2. 

# Tasks

Part 1: Import the dataset as a CSV file and create data frames directly on import than create a graph out of the data frame created. 

Part 2: Concatenate chunks into list & convert to Data Frame

Part 3: Remove duplicates

Part 4: Name Columns

Part 5: Output Data Frame

Part 6: Create vertices

Part 7: Show some vertices

Part 8: Show some edges

Part 9: Vertex in-Degree

Part 10: Vertex out-Degree

Part 11: Apply the motif findings

# Bonus:

Part 1: Vertex degree

Part 2: What are the most common destinations in the dataset from location to location?

Part 3: What is the station with the highest ratio of in degrees but fewest out degrees? As in, what station acts as almost a pure trip sink? A station where trips end at but rarely start from

Part 4: Save graphs generated to a file


# Features
Spark, Scala

# Configurations
Install GraphFrame jar packages.

# Input
## First

I used SparkContext to load the datasets.

```sh
    val conf = new SparkConf().setAppName("task1").setMaster("local");
    val sc = new SparkContext(conf);

    # 1-	Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
    val sqlContext = new org.apache.spark.sql.SQLContext(sc)

    # The First Dataset
    val TripDataset = sqlContext.read.option("header", "true")
      .csv("C:\\Users\\Michael\\Desktop\\UMKC\\Module 2\\Big Data Programming\\ICP5\\Datasets\\201508_trip_data.csv")
    TripDataset.createTempView("trip")

    # The Second Dataset
    val StationDataset = sqlContext.read.option("header", "true")
      .csv("C:\\Users\\Michael\\Desktop\\UMKC\\Module 2\\Big Data Programming\\ICP5\\Datasets\\201508_station_data.csv")
    StationDataset.createTempView("Station")

```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/input/1.PNG)


## Second
 There are many different methods to tickle part 2.
1. Using SQL.
2. Using the struct function.
3. Using the array function.
```sh
# 2.	Concatenate chunks into list & convert to Data Frame
    # Using sql
    val Two1 = sqlContext.sql("select (lat , long) as Dist from Station")
        #Two.show()

    //Using struct function which creates a tuple of provided columns
    val Two2 = StationDataset.withColumn("Dist", struct(StationDataset("lat"), StationDataset("long")))
       # Two2.show()

    # Using array
    val Two3 = StationDataset.withColumn("Dist", array("lat", "long"))
    Two3.show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/input/2.PNG)


## Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/output/2.PNG)


## Third

Also, in part 3, there is two ways to be answered.
1. Using distinct.
2. Using dropDuplicates.

```sh
    # 3.	Remove duplicates
    val StationData = StationDataset.distinct()
      .withColumnRenamed("station_id", "id")
#     StationData.show()

#    val StationData = StationDataset.dropDuplicates()
#        StationData.show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/input/3.PNG)


## Fourth
To rename columns, I used withColumnRenamed.

```sh
    # 4.	Name Columns
    val TripData = TripDataset.withColumnRenamed("Start Terminal", "src")
                        .withColumnRenamed("End Terminal", "dst")
#    TripData.show()

```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/input/4.PNG)

## Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/output/4.PNG)

## Finally

Creating the graph.

```sh
    val Data = GraphFrame(StationData, TripData)
    println("Total Number of Stations: " + Data.vertices.count)
    println("Total Number of Trips in Graph: " + Data.edges.count)

    #	Vertex in-Degree
    val in_Degree = Data.inDegrees
    in_Degree.show(5)

    #	Vertex out-Degree
    val out_Degree = Data.outDegrees
    out_Degree.show()

    #	Apply the motif findings
    val motifs: DataFrame = Data.find("(a)-[e]->(b); (b)-[e2]->(a)")
    motifs.show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/input/5.PNG)

## Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/output/f.PNG)

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/output/f1.PNG)


## Bonus

```sh
# Bonus: 1. Vertex degree
    val ver = Data.degrees
    ver.orderBy(desc("Degree")).limit(5)
    ver.show(5)

    # Bonus: 2. What are the most common destinations in the dataset from location to location?
    val topTrips = Data
      .edges
      .groupBy("src", "dst")
      .count()
      .orderBy(desc("count"))
      .limit(10)
    topTrips.show()

    # Bonus: 3. What is the station with the highest ratio of in degrees but fewest out degrees? As in, what station acts as almost a pure trip sink? A station where trips end at but rarely start from.
    val degreeRatio = in_Degree.join(out_Degree, in_Degree.col("id") === out_Degree.col("id"))
      .drop(out_Degree.col("id"))
      .selectExpr("id", "double(inDegree)/double(outDegree) as degreeRatio")
    degreeRatio.cache()

    println("Diaplay Ratio:" + degreeRatio.orderBy( desc("degreeRatio")).limit(10))
    degreeRatio.show()

    # Bonus: 4. Save graphs generated to a file.
#    degreeRatio.write.save("output")
#    degreeRatio.write.format("com.databricks.spark.csv").save("output1")
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/input/Bonus.PNG)


## Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/output/b1.PNG)

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP5/Documentation/output/b1.PNG)


# Limitations: 
- No limitations.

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
