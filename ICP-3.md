### Name: Hima Bindu Vatsavayi

### Class id: 36

### Aim: 

To perform matrix multiplication using map-reduce programming.

### Feature steps: 

* The program mainly has two phases: mapper and reducer phase.
* First, considering two input matrices M and N and the output matrix as P.
* The inputs can be seen as follows:

### Input M
![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP3/Documentation/input_m.JPG)

### Input N
![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP3/Documentation/input_n.JPG)

In the mapper phase, it will take the two input matrices and with the two input matrices it forms a key-value pairs. The obtained key values are stored which will be given to MatrixReduce phase. 

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP3/Documentation/matrix%20map.png)

In the reduce phase, it will take the key-value pairs. The Matrix Multiplication between both the matrices is usually done in this step. 

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP3/Documentation/matrix%20reduce.png)

 In the MatrixMultiplication, the output from Reducer Phase is taken and displayed.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP3/Documentation/matrix%20multiplication.png)

### Output p

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP3/Documentation/output.JPG)

### References:

[https://stackoverflow.com/questions/9708427/hadoop-matrix-multiplication](https://stackoverflow.com/questions/9708427/hadoop-matrix-multiplication)

