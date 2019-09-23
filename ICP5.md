# Topic ICP 5 (Using Sqoop to Transfer some Data) 

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/1920px-Apache_Sqoop_logo.svg.png)
---
# Introduction
This wiki explains what I have implemented for ICP-5 Big Data Programming. I used ***Sqoop*** for this implementation which is a SQL-to-Hadoop tool.

# Concept
***Sqoop*** is a transfer tool between Apache Hadoop and structured data stores such as relational databases. It is written in Java, and it is an open-source tool and part of ***Hadoop Stack***. ***Sqoop*** is developed to do bulk transfer of data that supports the most popular relational database, such as ***MySQL***, ***SQL Server***, ***PostgreSQL*** and ***Oracle***.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/main-qimg-d2bb15251c2964a7d86b359a10625298.png)

## How can be used
This tool can be used to load directly into Hive or Hbase tables by using the command line, for instance.


# Tasks

- ***[Task 1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/wiki/ICP5#Task-1) :*** Use ***Sqoop*** to import and export MySQL Tables to HDFS.
- ***[Task 2](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/wiki/ICP5#Task-2) :*** Create Hive Tables through HQL Script, Use ***Sqoop*** to import and export tables to Relational Databases.
- ***[Task 3](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/wiki/ICP5#Task-3) :*** Perform three queries from databases.

# Configurations
- Install Virtual Box.
- Install and open Cloudera in VM.
- Install java and sqoop.
- Install MySQL.
- Install Hive

# Features: 
- Hadoop, HDFS, Cloudera, MySQL, Hive,  and sqoop.


# Input/Output

## Task 1
### Use ***Sqoop*** to import and export MySQL Tables to HDFS.
- ***First:*** to start the MySQL service, the following command line is used:
```sh
$ sudo service mysqld start
 ```
- ***Second:*** to enter MySQL shell, I used this command :
```sh
$ mysql -u root -pcloudera
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/MySQL.JPG)

***then*** the following commands, I used for my implementation, are important for creating and using the database.
```sh
$ show databases; #it is to list the database if already existing.
$ create database db1; #it is to create a new database called db1.
$ use db1; #it is to use the db1 database that we have created.
 ```
- ***Third:*** I created a table called student with its attributes.
```sh
$ create table student(stu_id INT NOT NULL AUTO_INCREMENT, stu_name VARCHAR(100), stu_cources INT, PRIMARY KEY(stu_id));
 ```
- ***Fourth:*** inserting three data to the table.
```sh
$ insert into student values(1,"Khalid",3);
$ insert into student values(2,"Ahmed",4);
$ insert into student values(3,"Michael",2);
 ```
- ***Fifth:*** showing all the data in the table student.
```sh
$ select * from student;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/Task1.JPG)
---
### Importing the table
```sh
$ sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table student --m 1
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/Task1-1-1.JPG)

***Note:*** This command should not be from MySQL shell.
---
***Result***: to show the result of the importing step, I used the following commands.
```sh
$ hadoop fs -ls
$ hadoop fs -ls student/
$ hadoop fs -cat student/*
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/Task1-1-2.JPG)

### Exporting the table
1- ***First Step:*** Create a new table
```sh
$ create table NewStudent(stu_id INT NOT NULL AUTO_INCREMENT, stu_name VARCHAR(100), stu_cources INT, PRIMARY KEY(stu_id));
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/Task1-2-1.JPG)

2- ***Second:*** Exporting from HDFS to my New table.
```sh
$ sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table NewStudent --export-dir student/part-m-00000
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/Task1-2-2.JPG)

***The result*** 

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task1/Task1-2-3.JPG)


## Task 2
- Create Hive Tables through HQL Script, Use Sqoop to import and export tables to Relational Databases.

***First:***  For the first part, I modified the file ***tables-schemas.hql*** file, which I uploaded to my [source directory](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/ICP5/Source/schema/tables-schemas.hql), and use Hive to implement HQL script by the following command.

```sh
$ hive -f tables-schemas.hql
```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task2/Task2.JPG)

***Second:*** for the second part, I have created two simple tables.

1- I used Hive for the first table and load some data into it.
```sh
$ create table stu(stuid INT, stu_name STRING) row format delimited fields terminated by "," stored as textfile;
$ load data local inpath "/home/cloudera/Desktop/data/stu.txt" into table stu;
```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task2/Task2-2-1.JPG)

2- I used MySQL for the second table, and I kept it empty.
```sh
$ create table stuNew(stuid INT, stu_name VARCHAR(100));
```
### Exporting from ***Hive*** to ***MySQL***

```sh
$ sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table petrolNew --export-dir /user/hive/warehouse/petrol -m 1
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task2/Task2-2-2.JPG)

***The Output***

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task2/Task2-2-3.JPG)

### Importing from ***MySQL*** to ***Hive***
I have used a table that I already created and has some data.
```sh
$ sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table student --m 1 --hive-import --hive-table student
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task2/Task2-2-4.JPG)

***The Output***

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task2/Task2-2-5.JPG)

## Task 3
- Perform three queries from databases(***Statistics***, ***WordCount***, and ***Identifying pattern***).

### Creating a New table in MySQL for Task 3 and load the shakespeare data into it.
```sh
$ mysql> create table article(text LONGTEXT);
$ mysql> load data local infile '/home/cloudera/Downloads/shakespeare.txt' into table article;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-1.JPG)

### Importing the table from MySQL to Hive
```sh
$ sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table article --m 1 --hive-import --create-hive-table --hive-table New_Aarticle
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-2.JPG)

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-3.JPG)

### Statistics
```sh
$ analyze table New_article compute statistics;
 ```
![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/ICP5/Documentation/Task3/Task3-4.JPG)

### WordCount
```sh
$ SELECT word, count(1) AS count FROM (SELECT explode(split(text, '\\s')) AS word FROM New_article) w GROUP BY word ORDER BY word;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-5-1.JPG)

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-5-2.JPG)

### Identifying pattern
- For identifying pattern, I used ***the reqular expressions*** , which is useful in extracting information from any text. 

1- Here, I used ***regexp*** to get the data before a period.
```sh
$  select regexp_extract(text,'^([^\.]+)\.?',1) from new_article;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-6-1.JPG)

2- Here, I used it to replace the word ***http*** to ***link***.
```sh
$  select regexp_replace(text, "http", "link") from new_article;
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP5/Documentation/Task3/Task3-6-2.JPG)

# Limitations: 
- No limitations.


# References
1. https://sqoop.apache.org
2. https://github.com/apache/sqoop
3. https://www.slideshare.net/cloudera/the-hadoop-stack-then-now-and-in-the-future-eli-collins-charles-zedlewski-cloudera
4. https://www.edureka.co/blog/hadoop-ecosystem
5. https://blogs.apache.org/sqoop/entry/apache_sqoop_overview
6. https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF
