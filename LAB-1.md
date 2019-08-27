### Name: Hima Bindu Vatsavayi

### Class ID: 36

### AIM:

1. Implement Map Reduce algorithm for finding Facebook common friends problem and run the Map Reduce job on Apache Hadoop.

2.  Counting and Summing

3. Hive usecase for a dataset.

4. Solr usecase for a dataset.

### TASK 1: 

In map phase,the input data is split into blocks(i.e.,more number of inputs ) and will be formed in the format of key value pairs.  

In grouping phase, grouping of values with respective keys is done and this will be sent as input to reducer.

And in reducer phase, it will group the data and intersection is performed.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/1/map.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/1/reduce.PNG)

Input: 

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/1/input.PNG)

Output:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/1/output.PNG)

### TASK 2:

When we pass the input to the mapper class,it will categorize the input in the form of key value pairs and then passes the same to reducer class or reducer phase.

In reducer phase, the sum will be performed and it keeps count of the iterations. It gives the number of times a word  present in the document and then the sum will be added.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/2/map.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/2/reduce.PNG)

Inputs:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/2/input1.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/2/input2.PNG)

Output:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/2/output.PNG)

### TASK 3:

Consider a dataset and perform 10 Hive queries using builtin functions.

I considered the super-heroes dataset.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/creation.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/load.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/describe.PNG)

Query 1:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q1.PNG)

Query 2:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q2-1.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q2-2.PNG)

Query 3:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q3.PNG)

Query 4:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q4.PNG)

Query 5:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q5.PNG)

Query 6:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q6.PNG)

Query 7:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q7-1.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q7-2.PNG)

Query 8:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q8-1.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q8-2.PNG)

Query 9:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q9-1.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q9-2.PNG)

Query 10:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/3/q10.PNG)

### TASK 4:

Consider a dataset and perform 10 Solr queries using builtin functions.

I considered the super-heroes dataset.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solr1.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solr2.PNG)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/fulldata.PNG)

Query 1:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq1.PNG)

Query 2:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq2.PNG)

Query 3:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq3.PNG)

Query 4:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq4.PNG)

Query 5:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq5.PNG)

Query 6:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq6.PNG)

Query 7:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq7.PNG)

Query 8:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq8.PNG)

Query 9:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq9.PNG)

Query 10:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/LAB%201/Documentation/4/solrq10.PNG)