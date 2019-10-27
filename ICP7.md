# Topic ICP 7 (Using Cassandra to Perform some Queries) 

# Introduction
This wiki explains what I have implemented for ICP-7 Big Data Programming. I used Apache ***Cassandra***, a tool for a database management system that is scalable and offers available for the end-user.


## Tasks

- Create ***KEYSPACE*** and a table.
- Import the employees' data from the given dataset and apply the following quires: 
1. List the employee_id, lastname, jobtitle, and hiredate of employee from the employee table. 
2. List the lastname, salary, of the employees who are clerks.
3. List the lastname, job, salary, of every employee joined on 'February 18,2000'.
4. List lastname, and annual salary of all the employees.
5. Display employees' lastname, salary and manager values of those employees whose salary is 45000 from EMP table using select statement.

# Configurations
- Install Virtual Box.
- Install and open Kali in VM.
- Install Cassandra.

## ***First***: Installing Cassandra.
```sh
$ echo "deb http://www.apache.org/dist/cassandra/debian 311x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
$ curl https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install cassandra
 ```
## ***Second***: Starting Cassandra.
```sh
$ sudo service cassandra start
 ```
---
# Features:
Kali, Cassandra, and SSL.

# Input/Output
## Creating the table and copying the data into it.
***First:*** create the keyspace.
```sh
$ create keyspace data with replication={'class':'SimpleStrategy', 'replication_factor':1};
 ```
***Second:*** use it and create a table.
```sh
$ use data;
$ create table data.employee (employee_id int PRIMARY KEY, department text, lastname text, year_with_company int, hiredate text, jobtitle text, salary int, managerid int);
```
***Third:*** copy the data from the file into the table.
```sh
$ copy employee (employee_id, department, lastname, year_with_company, hiredate, jobtitle, salary, managerid) from '/home/Data/employee/employee_entries.csv' with DELIMITER='|' AND HEADER=TRUE;
```
***Last:*** display the data from the table.
```
$ select * from employee;
```
![Creation](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/creation.PNG)

## Query 1
```sh
$ select employee_id, lastname, jobtitle, hiredate from employee;
 ```
![cqlsh](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/c1.PNG)

## Query 2
```sh
$ select lastname, salary from employee where jobtitle = 'manager' ALLOW FILTERING;
 ```
![cqlsh](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/c2.PNG)

## Query 3
```sh
$ select lastname, jobtitle, salary from employee where hiredate='2000-02-18' ALLOW FILTERING;
 ```
![cqlsh](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/c3.PNG)

## Query 4
```sh
$ select lastname, salary from employee;
 ```
![cqlsh](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/c4.PNG)

## Query 5
```sh
$ select lastname, salary, managerid from employee where salary=45000 ALLOW FILTERING;
 ```
![cqlsh](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/c5.PNG)

## Addition

In order to use ***LIKE***, I had to custom an index.
 ```sh
$ create custom index fnprefix on employee (lastname) using 'org.apache.cassandra.index.sasi.SASIIndex';
 ```

## Query 6:
```sh
$ select * from employee where lastname LIKE 'j%';
 ```
![cqlsh](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP7/Documentation/c6.PNG)

# Limitations: 
- I have faced an issue with installing ***Cassandra*** on Cloudera so I decided to install it on Kali Linux.

# References
1. https://www.oreilly.com/library/view/cassandra-the-definitive/9781491933657/ch04.html
2. https://docs.datastax.com/en/archived/cql/3.3/cql/cql_reference/cqlCreateIndex.html
3. https://stackoverflow.com/questions/9905795/is-there-any-query-for-cassandra-as-same-as-sqllike-condition
4. https://docs.datastax.com/en/dse/6.7/cql/cql/cql_using/useInsertCopyCSV.html
