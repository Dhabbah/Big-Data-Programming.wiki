# Topic ICP 3 Module 2 (Implement quires on dataframe and SQL) 

# Introduction
This wiki shows what I have implemented for ICP-3 Module 2. 

# Tasks
## Part 1
1.	Import the dataset and create data frames directly on import. 
2.	Save data to file.
3.	Check for Duplicate records in the dataset.
4.	Apply Union operation on the dataset and order the output by Country Name alphabetically. 
5.	Use Groupby Query based on treatment.
## Part 2
1.	Apply the basic queries related to Joins and aggregate functions (at least 2)
2.	Write a query to fetch 13th Row in the dataset. 


# Features
Spark, Intellij and its plugins Scala.

# Input
## Part 1
**First**:
To import the dataset and create data frames, I had to use SQLContext. Also, I split the data for later usage.
![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input1.PNG)

**Second**: to save the file, there are two different ways. One is to use "save". and the second one is to use "format". With format, I could save the file as CSV.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input2.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output.PNG)

**Third**: to find the duplicate records, I used group by with count function.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input3.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output1.PNG)

**Fourth**: I used union on the two data frames I splitted previously, and I used order by country.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input4.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input4-1.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output2.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output3.PNG)

**Fifth**: This is a query based on group by using treatment column

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input5.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output4.PNG)

## Part 2

**First**: I used two different ways to perform join, and I used three aggregate functions.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input6.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input7.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output5.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output6.PNG)

**Aggregate Functions**

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output7.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output8.PNG)

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output9.PNG)

**Second**: To fetch the 13th row, I used take.

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/input8.PNG)

## Output

![image](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/M2ICP3/Documentation/output10.PNG)

# Limitations: 
- No limitations.

# References
1. https://spark.apache.org/docs/1.6.0/sql-programming-guide.html
2. https://mungingdata.com/apache-spark/deduplicating-and-collapsing/
3. https://www.zentut.com/sql-tutorial/sql-aggregate-functions/
4. https://stackoverflow.com/questions/30332619/how-to-sort-by-column-in-descending-order-in-spark-sql
5. https://stackoverflow.com/questions/45406762/how-to-get-the-last-row-from-dataframe
6. https://stackoverflow.com/questions/35243744/get-specific-row-from-spark-dataframe
7. https://stackoverflow.com/questions/24857650/issue-understanding-splitting-data-in-scala-using-randomsplit-for-machine-lear
8. https://spark.apache.org/docs/1.5.2/sql-programming-guide.html
9. https://stackoverflow.com/questions/40026335/in-spark-dataframe-how-to-get-duplicate-records-and-distinct-records-in-two-data
