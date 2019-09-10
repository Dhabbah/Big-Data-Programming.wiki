# Topic ICP 3 (Using MapReduce to perform Matrix Multiplier) 

# Introduction
This wiki explains what I have implemented for ICP-3 Big Data Programming. MapReduce is used to perform a Matrix Multiplication. In math, it is a binary operation which produces a matrix from two matrices. It performs the elements multiplication by rows and columns, then collecting the whole element of the array.

## Concept
- ***Map function*** will produce a key and value for each element in the matrix provided. 
- ***Reduce function*** will sort the key-value pairs and determine which values need to multiply together. After the multiplication, it determines which ones need to be added together.
 
## Task
- Create a MapReduce Program to perform the task of matrix multiplication.

# Configurations
- Install Virtual Box.
- Install and open Cloudera in VM.
- install Eclipse and use it for creating the jar files.

# Features: 
- Hadoop, HDFS, MapReduce, Cloudera, and java is used in Eclipse.

# Input
To perform the MapReduce function, I have created two files named ***m.txt*** and ***n.txt***, which contain one matrix in each one. 
1. The first matrix is stored in file ***m.txt***.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP3/Documentation/input1.JPG)
---
2. The second matrix is stored in file ***n.txt***.

![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP3/Documentation/input2.JPG)

I used the below commands to copy the files to HDFS system.
```sh
$ hdfs dfs -put m.txt /user/cloudera/ICP3/input
$ hdfs dfs -put n.txt /user/cloudera/ICP3/input
```
Then I used the following command to perform MapReduce after using Eclipse to export my .jar file. 

```sh
$ Hadoop jar ICP3.jar Dhabbah.com.mapreduce.MatrixMultiply /user/cloudera/ICP3/input /user/cloudera/ICP3/output
```
where:
- ***ICP3.jar*** is the MapReduce file I exported by Eclipse.
- ***dhabbah.com.mapreduce*** is the name of the package.
- ***MatrixMultiply*** is the name of the class.
- ***/user/cloudera/ICP3/input*** is the path to my input files.
- ***/user/cloudera/ICP3/output*** is the  path for my output file.

The paths are declared in the main class using args.

```sh
public class MatrixMultiply {

    public static void main(String[] args) throws Exception {
        if (args.length != 2) {
            System.err.println("Usage: MatrixMultiply <in_dir> <out_dir>");
            System.exit(2);
        }
        Configuration conf = new Configuration();
        // M is an m-by-n matrix; N is an n-by-p matrix.
        conf.set("m", "1000");
        conf.set("n", "100");
        conf.set("p", "1000");
        @SuppressWarnings("deprecation")
        Job job = new Job(conf, "MatrixMultiply");
        job.setJarByClass(MatrixMultiply.class);
        job.setOutputKeyClass(Text.class);
        job.setOutputValueClass(Text.class);
        job.setMapperClass(Map.class);
        job.setReducerClass(Reduce.class);
        job.setInputFormatClass(TextInputFormat.class);
        job.setOutputFormatClass(TextOutputFormat.class);

        FileInputFormat.addInputPath(job, new Path(args[0]));
        FileOutputFormat.setOutputPath(job, new Path(args[1]));

        job.waitForCompletion(true);
    }
}
```
***The mapper function looks like this***

```sh
public class Map
        extends org.apache.hadoop.mapreduce.Mapper<LongWritable, Text, Text, Text> {
    @Override
    public void map(LongWritable key, Text value, Context context)
            throws IOException, InterruptedException {
        Configuration conf = context.getConfiguration();
        int m = Integer.parseInt(conf.get("m"));
        int p = Integer.parseInt(conf.get("p"));
        String line = value.toString();
        // (M, i, j, Mij);
        String[] indicesAndValue = line.split(",");
        Text outputKey = new Text();
        Text outputValue = new Text();
        if (indicesAndValue[0].equals("m")) {
            for (int k = 0; k < p; k++) {
                outputKey.set(indicesAndValue[1] + "," + k);
                // outputKey.set(i,k);
                outputValue.set(indicesAndValue[0] + "," + indicesAndValue[2] + "," + indicesAndValue[3]);
                // outputValue.set(M,j,Mij);
                context.write(outputKey, outputValue);
            }
        } else {
            // (N, j, k, Njk);
            for (int i = 0; i < m; i++) {
                outputKey.set(i + "," + indicesAndValue[2]);
                outputValue.set("n," + indicesAndValue[1] + "," + indicesAndValue[3]);
                context.write(outputKey, outputValue);
            }
        }
    }
}
 ```
***The reducer function looks like this***
```sh
public class Reduce
        extends org.apache.hadoop.mapreduce.Reducer<Text, Text, Text, Text> {
    @Override
    public void reduce(Text key, Iterable<Text> values, Context context)
            throws IOException, InterruptedException {
        String[] value;
        //key=(i,k),
        //Values = [(M/N,j,V/W),..]
        HashMap<Integer, Float> hashA = new HashMap<Integer, Float>();
        HashMap<Integer, Float> hashB = new HashMap<Integer, Float>();
        for (Text val : values) {
            value = val.toString().split(",");
            if (value[0].equals("m")) {
                hashA.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));
            } else {
                hashB.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));
            }
        }
        int n = Integer.parseInt(context.getConfiguration().get("m"));
        float result = 0.0f;
        float m_ij;
        float n_jk;
        for (int j = 0; j < n; j++) {
            m_ij = hashA.containsKey(j) ? hashA.get(j) : 0.0f;
            n_jk = hashB.containsKey(j) ? hashB.get(j) : 0.0f;
            result += m_ij * n_jk;
        }
        if (result != 0.0f) {
            context.write(null,
                    new Text(key.toString() + "," + Float.toString(result)));
        }
    }
}
 ```
***Note:*** full source code is available in ICP3 source directory and the reference.

# Output
 Here is the output for performing Matrix Multiplier using MapReduce.
![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/ICP3/Documentation/output.JPG)

# Limitations: 
- I have to provide two paths in the command line, one is for the input files and the other is for saving the output, but this is because how the source code is developed.

# References
1. https://en.wikipedia.org/wiki/Matrix_multiplication
2. http://www.mathcs.emory.edu/~cheung/Courses/554/Syllabus/9-parallel/matrix-mult.html
3. https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/
4. http://www.ehadoopinfo.com/2017/10/mr5-matrix-multiplication-using.htm
