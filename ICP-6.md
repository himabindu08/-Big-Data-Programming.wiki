### Name: Hima Bindu Vatsavayi

### Class ID: 36

### Aim:
1.Film Dataset:

[https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv](https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv)

ICP question: Execute any 5 queries on the given dataset

2.Books Dataset:

[https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv](https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv)

ICP question: Execute any 5 queries on the given dataset

Bonus: 

1.Use a new dataset or existing dataset

2.Perform partial match, fuzzy search and proximity search

### Tools and technologies used: Cloudera, Solr 

### 1. Films Dataset:

For Films dataset, perform the below set of solr commands, and update the schema.xml file. Then perform the below queries on the dataset.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/Screenshot1.jpg)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/image2.jpg)

1. To perform query to list all the films whose initial release date is in between "2000-09-07 and 2019-01-01"

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/image4.jpg)

2. To perform query to list all the films which has genre as "Thriller"

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/image5.jpg)

3. To perform query to list all the details of the film with name "Angel Eyes".

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/image6.jpg)

4. To perform query to list all the films directed by director with name="John Herzfeld".

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/image7.jpg)

5. To perform query to display all the films with initial release date as "2002-01-01".

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Films/image8.jpg)

### 2. Books Dataset

For books dataset as above perform the below set of solr commands and perform the queries.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Books/Solr%20commands.png)

1. Query to display all the contents in the dataset

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Books/display.png)

2. Query to fetch the results of price sorted with descending order

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Books/price%20desc.png)

3. Query to display the range of price - "price:[4.99 TO 7.99]"

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Books/Price%20Range.png)

4. Query to display the author name

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Books/Price%20and%20Author.png)

5. Query to display the retrieval of data from the particular row.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Books/retrive%20of%20data.png)

### BONUS:

1. Query to fetch the proximity search - displays the word within the given range of search

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Bonus/proximity.png)

2. Query to fetch the fuzzy search - displays the results similar to the given word

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Bonus/fuzzy%20_bonus.png)

3. Query to fetch the partial search

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP6/Bonus/regex.png)



