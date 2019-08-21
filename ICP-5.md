### Name: Hima Bindu Vatsavayi

### Class ID: 36

### Aim:

1. Use Sqoop to import and export mySQL Tables to HDFS.

2. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases

3. Perform three queries from databases.

### Tools and technologies used: 
   * Cloudera
   * Terminal
   * mySQL
   * Sqoop
   * Hive

### Part 1

Create a database with name 'db1'.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-create%20db.png)

* Create a table 'acad' and insert values into it.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-create%20table.png)

The output of the table is as below.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-table%20result.png)

* Importing the table into HDFS.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-sqoop%20import1.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-sqoop%20import2.png)

* Listing the files on the Hadoop file system.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-hadoop%20ls%20commands.png)

* Importing into target directory.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-importing%20into%20target%20directory1.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-importing%20into%20target%20directory2.png)

* Creating a table employee.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-create%20table%20for%20exporting1.png)

* Export the table employee from Hadoop file system to mySQL.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-sqoop%20export%20command.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-sqoop%20export%20result.png)

* Display the employee table.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/1-table%20employee%20result.png)

### Part 2

* Start hive
* Create table part2 in mySQL

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-create%20table%20part2.png)

* Import the part2 table from mySQL to hive.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-sqoop%20import1.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-sqoop%20import%202.png)

* Show and describe tables.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-show%20and%20describe%20table.png)

Display the table 

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-start%20hive.png)

* Create a table 'emp' in hive, and load the data from acad table.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-table%20emp%20and%20load%20data%20inpath.png)

* Use the hadoop ls command to find the location of the emp table.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-location%20of%20hive%20tables.png)

* Create another table 'empNew' to be used as target table.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-create%20mysql%20target%20table%20empNew.png)

* Export the table from hive to mySQL using sqoop to empNew.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-hivetosql1.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-hivetosql2.png)

* Display the exported table empNew.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/2-hive%20to%20mysql%20table%20result.png)

### Part 3

* Firstly, creating a SQL table part3, and loading the shakespeare.txt data into the table.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-create%20sql%20part3%20table%20load%20shakespeare%20data.png)

* Now importing the part3 table into the hive.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-sql%20import%20part3%201.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-sql%20import%20part3%202.png)

* Now result that it is successfully imported

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-imported%20part3%20to%20hive.png)

In order to perform statistics, wordcount and to identify patterns, first we need to create a table wordcount from shakespeare.txt file.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20creation%201.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20creation%202.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20creation%203.png)

* output to perform statistics on the data.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-perform%20statistics.png)

*  output to perform wordcount on the data.

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20result%201.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20result%202.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20result%203.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-table%20wordcount%20result%204.png)

* identify patterns

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-identify%20patterns%201.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-identify%20patterns%202.png)

![](https://github.com/himabindu08/-Big-Data-Programming/blob/master/ICP5/Documentation/3-identify%20patterns%203.png)
