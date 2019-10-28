# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 6 | kmdk2t@mail.umkc.edu |
| Awais Ahmad Khan| 14 | aakpmd@mail.umkc.edu |
| Shah Rukh Rukh Khan | 15 | srkhvx@mail.umkc.edu |

# Section 1: Goals and Objectives
	 	 	
## I. Motivation

Our goal is to develop a system, which will deal with a big dataset of criminal activities. These activities have many kinds of crimes happening in Kansas City. This system first aims to analyze illegal criminal data based on a variety of features. The second section of it will focus on having visualizations about the offenses. As a result, the system will have a backend that will send the data to the frontend, so that the users will be able to receive the data along with its visualization.

## III. Objectives
The objectives are as follows:
1. Clean the dataset we have for criminal activities in Kansa City in 2018 from null values and have appropriate features.
2. Implement some queries using Hadoop stack and Apache Spark.
3. Use a MapReduce function.
4. Develop exciting visualizations.

## IV.  Features

 We aim to use Hadoop, HDFS, MapReduce, Hive, sqoop, Solr, and Apache Spark.




# Section 2: Increment 1

## I. Dataset

We are using a dataset from Kansas city’s open data. This dataset contains information about crimes had been occurred in the region. It contains () offenses. We aim to first clean and then analyze this data using Hadoop stack to gain an accurate insight and understanding of crimes. Firearm used, age, location, and involvement are instances of features that this dataset has.
	 	 	
## II. Analysis

Examples of approaches we used in this section are removing null values using two different methods ,  Python and Excel pivoting

## III. Implementation

First, we have tried to use Python to clean the dataset from null values. We used pandas to read the dataset and get some information about it, as shown below.

 ![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/1.PNG)

Then we displayed three rows from the data to have a good idea about it.
 
 ![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/2.PNG)


In order to work with the dataset, we need to know some information about the features like how many objects there are as well as with integer and float numbers.
 
 ![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/3.PNG)


After having excellent knowledge about the datatype used, we displayed the null values in order to know how many they are.
 
 ![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/4.PNG)

We found out that there is a lot of null values to deal with. In order to clean the null values, most of them are essential, and we cannot use a method like the mean function, which takes the average value and stores it in those null values, so we used dropna to drop the null values as shown below 
 
 ![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/5.PNG)

Because the number is significantly reduced, we had to use another method to clean the data, so we used Excel pivoting. As a result, we got 51380 rows.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/6.PNG)

 
Splitting the date 
DatetimeIndex was used to split the date into three columns as shown below
 
  ![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/7.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/8.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/Project/Documentation/9.PNG)

 

## IV. Preliminary Results 
For this increment, we have our dataset clean and ready for implementing the quires through Hadoop stack as well as Spark. 

## V. Project Management

### Implementation status report 
**Work completed**

We have cleaned the dataset by using different methods like using the pandas library in Python.
-	Khalid was able to clean the null values by using pandas, but it reduced the number of rows from 128938 to 23305. 
-	We needed to use as big data as we could, so Shah Rukh and Awais were working with Excel pivoting, and we got a clean data that has 51380 rows.
-	Khalid was able to split the column of date into three, day, month, and year.

**Work to be completed**

By using Apache Hadoop and Spark, we aim to create tables and load the dataset into it. Then we implement queries for use cases based on the crime rate. Consequently, the result of these queries will be used to create visualizations to showcase the insightful findings in the dataset.
Queries:
1. List real-life numbers of violence offense with the type of it in Kansas City. [Khalid]
2. Display the total number of crimes, which firearm has been used. [Shah Rukh]
3. Find all violence offense, which take place on April. [Awais]
4. Perform Wordcount to list all the crimes happen on a specific area. [Khalid]
5. Compare the total  number between the offense happened during the week and the weekend using MapReduce [Khalid].
6. How many males and females involved on these offenses?[Awais]
7. List how many suspect, victim, and arrestee using Wordcount. [Shah Rukh]
8. List the total number of stealing along with its location. [Shah Rukh]
9. Find how many Asian, Black or African American, American Indian or Alaska Native, Native Hawaiian or other Pacific Islander, White, and Unknown. [Awais]

In addition, everyone is responsible for getting his result ready for the visualization, and all of us will be working to develop the dashboard. 

- Khalid will be responsible about developing the frontend and backend.
- Awais will be focusing on data gathering and extraction, and then manual cleaning through excel. Also, trying to make the data online on mongodb to access the data directly.
- Shah Rukh will be working on the data extraction through API. Data cleaning of longitudes and latitudes and gathering of correct locations through python geolocation API.


## VI. Issues and Concerns

At this point, we do not have any issues. However, we have a concern about whether we are going to be able to develop a dashboard that has backend and frontend for the users so that the users will have an interesting visualization.

## VII. References
[1]. KCPD Crime Data 2018: https://data.kcmo.org/Crime/KCPD-Crime-Data-2018/dmjw-d28i/data.

[2]. Pandas.DataFrame.dropna: https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.dropna.html

[3]. Drop Rows with NAN/ NA: http://www.datasciencemadesimple.com/drop-rows-with-nan-na-drop-missing-value-in-pandas-python-2

[4]. Pandas.DatetimeIndex: https://pandas.pydata.org/pandas-docs/version/0.23.4/generated/pandas.DatetimeIndex.html

[5].  Pivot Tables: https://www.excel-easy.com/data-analysis/pivot-tables.html