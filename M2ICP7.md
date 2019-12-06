# Topic ICP 7 Module 2 (Spark Clustering, Regression & Classification/Python & Scala) 

| Python | PySpark |
| :------: | :------: |
| ![image1](https://www.python.org/static/community_logos/python-logo-master-v3-TM.png) | ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/logo/1.jpg?raw=true) | 

[The Video Link](https://youtu.be/9lSRRVkw910)

# Introduction
This ICP aims to utilize machine learning algorithms using Python. Machine learning is a subfield of AI, which allows us to create models that learn from data sets.  I used Pyspark to implement it in python.

# Tasks
Implement the following machine learning algorithms. 

**Part 1:** Classification

By using the following datasets:

- [Acute+Inflammations](https://archive.ics.uci.edu/ml/datasets/Acute+Inflammations)
- [Adult](https://archive.ics.uci.edu/ml/datasets/Adult)

Implement the following algorithms:

1. Naïve Bayes

2. Decision Tree

3. Random Forest


**Part 2:** Clustering


By using the following datasets:

- [Diabetes](https://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008)

Implement the following algorithms:

1. KMeans

**Part 3:** Regression

By using the following datasets:

- [Automobile](https://archive.ics.uci.edu/ml/datasets/Automobile)

Implement the following algorithms:

1. Linear Regression

2. Logistic Regression


# Features
Spark, Python, pyspark

# Input
**First**, I imported the libraries, which were significant for this ICP.

```sh
from pyspark.sql import SparkSession
from pyspark.ml.feature import VectorAssembler
import os
os.environ["SPARK_HOME"] = "C:/spark-2.4.4-bin-hadoop2.7"
os.environ["HADOOP_HOME"] = "C:/winutils"
# Creating spark session
spark = SparkSession.builder.appName("ICP7").getOrCreate()
spark.sparkContext.setLogLevel("ERROR")
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/1.JPG)

**Second**, I loaded the dataset using sparkContext.


```sh
# Loading the dataset
ICP = spark.read.load("D:/Datasets/Classification/adult.csv", format="csv", header=True, delimiter=",")
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/2.JPG)

***Note:*** To load the dataset, I followed the same step for all the questions.


## Part 1: Classification

To show the first four data from the dataset, I used the following command with the help of pandas.

```sh
import pandas as pd
pd.DataFrame(ICP.take(4), columns=ICP.columns).transpose()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/3.JPG)


Then I have selected the numeric features using the following command:

```sh
ICP = ICP.select("age","fnlwgt","capital-gain","capital-loss","education-num","hours-per-week","income")
ICP.show()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/4.JPG)


I used the below command to display how many rows in this dataset.

```sh
print("The number of rows: ")
ICP.count()
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/5.JPG)

Now, to train a model I needed to have features for training which I have already chosen, and a target that I wanted to predict.

For the target, I used income feature.

However, we need it as a numeric, so I used the stringIndexer to do feature scaling as shown below.

```sh
from pyspark.ml.feature import StringIndexer
indexer = StringIndexer(inputCol="income", outputCol="label") 
ICP7 = indexer.fit(ICP).transform(ICP) 
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/6.JPG)

Then change all the features to an integer, and use vector assembler.

```sh
from pyspark.sql.types import *

# Change column type
ICP7 = ICP7.withColumn("age", ICP7["age"].cast(IntegerType()))
ICP7 = ICP7.withColumn("fnlwgt", ICP7["fnlwgt"].cast(IntegerType()))
ICP7 = ICP7.withColumn("capital-gain", ICP7["capital-gain"].cast(IntegerType()))
ICP7 = ICP7.withColumn("capital-loss", ICP7["capital-loss"].cast(IntegerType()))
ICP7 = ICP7.withColumn("education-num", ICP7["education-num"].cast(IntegerType()))
ICP7 = ICP7.withColumn("hours-per-week", ICP7["hours-per-week"].cast(IntegerType()))
```

```sh
# Create vector assembler for feature columns
VAssembler = VectorAssembler(inputCols=ICP7.columns[:5], outputCol="features")
ICP7 = VAssembler.transform(ICP7)
```

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/7.JPG)

**Finally**, I selected the label, which is our target, and the features. Then I split the data 70% for training and 30% for testing.

```sh
# Split the dataset into training and testing data sets
ICPx = ICP7.select("label", "features")
# Split the crime dataset into training and testing data sets
X_train, x_test = ICPx.randomSplit([0.7, 0.3])
```


### Naïve Bayes

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/8.JPG)

### Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/9.JPG)

To show the accuracy

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/10.JPG)

### Decision Tree

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/11.JPG)

### Random Forest

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/12.JPG)

## Part 2: Clustering

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/13.JPG)

## Part 3: Linear and Logistic Regression

For this part, I used a continuous feature for the linear regression whereas I used a code to have a binary feature for logistic regression. 

### Linear Regression

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/14.JPG)

### Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/15.JPG)

### Logistic Regression

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/16.JPG)

### Output

![image](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP7/Documentation/17.JPG)


# Limitations: 
- There were no limitations.

# References
1. http://spark.apache.org/docs/1.4.1/mllib-guide.html

2. http://www.slideshare.net/jeykottalam/mllib

3. http://www.slideshare.net/Hadoop_Summit

4. http://www.slideshare.net/rahuldausa/introduction-to-machine-learning

