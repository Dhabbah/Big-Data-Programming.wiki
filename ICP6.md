# Topic ICP 6 (Using Solr to Perform some Queries) 

# Introduction
This wiki explains what I have implemented for ICP-6 Big Data Programming. I used Apache Solr, a tool written in Java for Full-text search.

As mentioned in the lesson plan file, "***Solr*** is highly reliable, scalable and fault-tolerant, providing distributed indexing, replication, and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites."

## Tasks

- Execute any 5 queries on the given dataset [***Film Dataset***](https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv). 

- Execute any 5 queries on the given dataset [***Books Dataset***](https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv). 

# Configurations
- Install Virtual Box.
- Install and open Cloudera in VM.
- Solr is already installed in Cloudera.
- Changing the schema file for the ***Film Dataset***
## ***First***: Changing the schema and creating a collection for the first task.
1- Generating a new instance using the below command:
```sh
$ solrctl instancedir --generate /tmp/films
 ```
2- To open the schema file, I used ***gedit***, which comes with the system.
```sh
$ gedit /tmp/films/conf/schema.xml
 ```
3- Then I added the missing fields to it and saved it.
```sh
<field name="directed_by" type="string" indexed="true" stored="true" />
   <field name="genre" type="string" indexed="true" stored="true" />
   <field name="initial_release_date" type="string" indexed="true" stored="true" />
 ```
4- Finally, I created a new instance from this schema and created my collection from it.
```sh
$ solrctl instancedir --create films /tmp/films
$ solrctl collection --create films
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/configuration.JPG)

## ***Second***: creating a collection for the second task.
```sh
$ solrctl instancedir --generate $HOME/new_instance
$ solrctl instancedir --create newcollection $HOME/new_instance
$ solrctl collection --create newcollection -s 1
 ```
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/configuration1.JPG)

# Features: 
- Hadoop, HDFS, Cloudera, and Solr.

# Input/Output

## Task 1

### Inserting the dataset into Solr
- Through the document section, the dataset should be submitted.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/1.JPG)

### Performing Queries.
1. Query 1 (Display the data based on  ***Fuzzy Search***).

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/Fuzzy_search.JPG)

2. Query 2 (Display the data based on ***Proximity Search***).

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/Proximity_Search.JPG)

3. Query 3 (Display the data based on "name:Hanuman*").

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/q1.JPG)

4. Query 4 (Display the data based on "name:Hanuman* OR genre:Animation*") the function -or- is used.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/q2.JPG)

5. Query 5 (Display the data based on "initial_release_data:[2006 TO *]").

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task1/q3.JPG)


## Task 2

### Inserting the dataset into Solr
- Same step for submitting the dataset; through the document section.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/Task2.JPG)

### Performing Queries.
1. Query 1 (Display the data based on ***"id:0812521390"***).

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/q1.JPG)

2. Query 2 (Display the data based on ***"cat:book AND author:Steven Brust"*** ) the function -AND- is used.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/q2.JPG)

3. Query 3 (Display the data based on "price:[6.99 TO *]").

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/q3.JPG)

4. Query 4 (Display the data based on "price:[6.99 TO *] AND genre_s:scifi").

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/q4.JPG)

5. Query 5 (Display the data based on ***"price:[5.99 TO 6.99] AND in_Stock:true"***).

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP6/Documentation/Task2/q5.JPG)


---

# Limitations: 
- I have faced an issue with the film-database schema, but I resolved it by updating the dynamic field.

# References
1. http://www.lucenetutorial.com/lucene-vs-solr.html
2. https://www.cloudera.com/documentation/enterprise/5-14-x/topics/search_solrctl_ref.html
3. https://hadoop.rcc.uchicago.edu:7183/static/help/topics/search_solrctl_examples.html
4. https://umkc.app.box.com/s/dqymx62ysoipti7lyaqszpgnln6n2wd4