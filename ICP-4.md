# HIVE

Hive is a data warehousing system used to store structured data on Hadoop file system. It provides an easy way to query data by execution of Hadoop MapReduce. 

### 1) Create Hive Tables and Perform Queries for Use Case based on Petrol Data
### Order by:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/1_orderby.PNG)

### Group by:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/1_groupby.PNG)

### Sort by:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/1_sortby.PNG)

### Cluster by:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/clusterby.PNG)

### Distribute by:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/distribute_by.PNG)
Cluster by and distribute by are same as sort by except they are run on reducers. The main difference between cluster by and distribute by is that cluster by sorts the results and distribute by does not sort.

### List all distributors who have this difference, along with the year and the difference which they have in that year.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/1_conditions.PNG)

### 2)Create Hive Tables and Perform Queries for Use Case based on Olympics Data

Created Olympic table and loaded data into the table.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/olympic.PNG)

###  List the total number of medals won by each country in swimming
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/olympic_1.PNG)

### Display real life number of medals India won year wise
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/olympic_2.PNG)

### Find the total number of medals each country won display the name along with total medals
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/olympic_3.PNG)

### Find the real life number of gold medals each country won
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/olympic_4.PNG)

### Country with medals for Shooting, year wise classification
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/olympic_5.PNG)

3)Create Hive Tables and Perform Queries for Use Case based on Movielens dataset which has 3 datasets as movies, users and ratings.

### List all movies with genre of movie is “Action” and “Drama”
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/3_1.PNG)

### List movie ids of all movies with rating equal to 5
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/3_2.PNG)

### Find top 11 average rated "Action" movies with descending order of rating
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%204/Documentation/3_3.PNG)

