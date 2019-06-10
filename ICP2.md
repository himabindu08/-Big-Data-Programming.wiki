### Name - Hima Bindu Vatsavayi
### Class ID - 32

### Aim:
1.Counting the frequency of words in the given input with Map-Reduce algorithm.

2.Counting the frequency of odd number and even numbers in the given input with Map-Reduce algorithm.

3.Using Usecase Count the frequency of characters in the given input with Map-Reduce algorithm.

### Code explaination:

1.
In this we have WordCount class, where we have mapper function and reducer function. In the Mapper function, the input file is taken and the key pairs are formed for the words given. In the Reducer function, The words are shuffled, count of the words is done and output is given.

### Input:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP2/Documentation/binin1.JPG)

### Output:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP2/Documentation/binout1.JPG)

2.
In this, In the inputs given are taken, the number of even and odd numbers given are counted and given as output. Similar to first one, we have mapper and reducer function. In the mapper function, it is checked whether the given number is even or odd. The key pairs are formed. In the reducer function, the number of even and odd numbers are counted.

### Input:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP2/Documentation/binin2.JPG)

### Output:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP2/Documentation/binout2.JPG)

3.
This is similar to the word count, but here the frequency of characters are counted.

### Input:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP2/Documentation/binin3.JPG)

### Output:

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP2/Documentation/binout3.JPG)



