**Topic** ICP 1
# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah | 14 | kmdk2t@mail.umkc.edu |

# Introduction
This wiki explains what I have implemented in ICP-1 Big Data Programming. For this ICP, I had to use Cloudera in Oracle VM VirtualBox. Cloudera provides software, such as Hadoop, Hive, Hbase, Hue and so on.
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP1/Documentation/1.JPG)

# Task
I was given two datasets:
- Dataset1: 
https://umkc.box.com/s/ums4eav9ms5ejlyo7m5qnruhq917zafr
- Dataset2: 
https://umkc.box.com/s/gwha5sfufjat6o1cg2wcbturni9fsvmr

I was required to follow these steps below to complete this ICP
1. Using the given dataset to load them in hadoop hdfs, which is the Hadoop Distributed File System that utilizes big data on commodity hardware.
2. Appending the second file to the first.
3. Using Hue to visualize them. (Hue is an interface for Hadoop components that can be accessed from the user's browser)
4. Viewing the first and last lines of the file after merging using hdfs command.
4. Creating a new file and load it into HDFS and append all files.

# Features: Hadoop and HDFS

# Input
```sh
# The first command is for creating a new folder called Khalid
# The second one is for loading the dataset into HDFS system.
```
- hadoop fs -mkdir /user/cloudera/Khalid 
- hadoop fs -put shakespeare.txt /user/cloudera/Khalid
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP1/Documentation/2.JPG)
```sh
# In order to append the datasets, I used appendToFile.
```
- hdfs dfs -appendToFile word_list.txt /user/cloudera/Khalid/shakespeare.txt
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP1/Documentation/3.JPG)
```sh
# These two are for showing some lines from the dataset; however, to display the first five lines, head is used, but I used tail to display the last 5 lines.
# Note: number 5 is the number of lines that will be displayed.
```
- hdfs dfs -cat /user/cloudera/Khalid/shakespeare.txt | head -n 5
- hdfs dfs -cat /user/cloudera/Khalid/shakespeare.txt |tail -n 5
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP1/Documentation/4.JPG)

- touch NewFile.txt
- hadoop fs -put NewFile.txt /user/cloudera/Khalid
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP1/Documentation/5.JPG)

# Output
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP1/Documentation/6.JPG)

# Limitations: There were no limitations.
# References
1. https://www.cloudera.com/
2. https://www.virtualbox.org/
3. https://hadoop.apache.org/docs/r2.4.1/hadoop-project-dist/hadoop-common/FileSystemShell.html
4. https://hortonworks.com/tutorial/manage-files-on-hdfs-via-cli-ambari-files-view/section/1
