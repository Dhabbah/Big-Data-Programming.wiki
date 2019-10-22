# Topic ICP 2 Module 2 (Using MapReduce on Spark/Python/Scala (part-2)) 

# Introduction
This wiki explains what I have implemented for ICP-2 Module 2. It is like the first ICP in this Module, but implementing the tasks using some algorithms.

# Tasks
I was given two tasks:
- ***The first task is*** about implementing the Merge Sort algorithm, which is a divide and conquer algorithm, by creating a Map-Reduce program. It divides input array into two halves, calls itself for the two halves and then merges the two sorted halves. 

- ***The second task is*** implementing a depth-first search in Graph.

# Features
Java, spark, Intellij and its plugins Scala.

# Input
## Task 1
For this task, I had my data as a list of numbers. Then I did parallelization in order to use RDD.

here is the method for the merge sort algorithm
```sh
 def mergeSort(xs: List[Int]): List[Int] = {
      val n = xs.length / 2
      if (n == 0) xs
      else {
        def merge(xs: List[Int], ys: List[Int]): List[Int] =
          (xs, ys) match {
            case(Nil, ys) => ys
            case(xs, Nil) => xs
            case(x :: xs1, y :: ys1) =>
              if (x < y) x::merge(xs1, ys)
              else y :: merge(xs, ys1)
          }
        val (left, right) = xs splitAt(n)
        merge(mergeSort(left), mergeSort(right))
      }
    }
```
***Note:*** I had an issue about the parallelization, but I fixed it by using collect().toList.

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP2/Documentation/1.PNG)

## Task 2

For this task, I also used a method to get the vertexes and their lists in a graph. Then it will get the visited points by declaring the start point.

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP2/Documentation/2.PNG)

## Breadth-First Search
I tried to implement Breadth-First Search, as shown below.


![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP2/Documentation/3.PNG)

# Output
1- Here is the output for the first task

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP2/Documentation/output-1.PNG)


2- The output for the second task

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP2/Documentation/output-2.PNG)

3- Breadth First Search

![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/M2ICP2/Documentation/output-3.PNG)

# Limitations: 
- No limitations.

# References
1. https://dzone.com/articles/how-could-scala-do-merge-sort
2. http://dublintech.blogspot.com/2013/05/how-could-scala-do-merge-sort.html
3. https://www.geeksforgeeks.org/scala-list-filternot-method-with-example/
4. https://stackoverflow.com/questions/31112361/how-to-covert-mappartitionsrdd-to-list-or-vector-then-export-as-csv-file
5. https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala