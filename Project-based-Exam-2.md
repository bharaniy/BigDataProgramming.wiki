# Project Based Exam 2

### Team Members:

* Bharani Yellanki
* Aneesh Anne
* Sahithya Gadde
* Bhavya sri 

Apache Spark: It is an open-source distributed general-purpose cluster-computing framework. Spark is mainly used for programming entire clusters with implicit data parallelism and fault tolerance. It was developed at the University of California, Berkeley's AMPLab.

## Part 1:

### Objective:
Implemention of MapReduce algorithm to find Facebook common friends and run the MapReduce job on Apache Spark:
This was implemented in Pycharm IDE using Pyspark libraries. A python project using Conda environment was created. The input files were added into the project. 
The required packages were imported. A python class called mutualfriends was created. 

### Approach:
Let us consider the input to be as "A -> B C, B -> A C E, C -> A D, D -> A B E, E -> B C D". 
In the mapper part, we find the mutual friends of 2 people, for example of A and D, the mutual friends are B. This is the output of mapper part. In the reducer part, we group them on the mutual pair keys and then reduces them to output the friends list.

Create a reducer class where the data is grouped based on the key values (A,B) or (B,C) and their list of friends as produced. Then finally reduced to find the mutual friends of (A,B).

A main method which acts as a driver to set mapper and reducer class which takes the input and produces the output.

In the mapper class, all the lines of the input file will be split on " " and the main person will be the source and the persons friends will be the rest of the variable of length=2. Preparation of keys as (A,B) is done on the basis of the list of friends of A and B specified in the input file.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/Code1.PNG)

In the reducer class, the output from the mapper is which is key value pairs will be put together on key values (A,B) and the list of friends and then aggregated to mutual friends, as the reduced output.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/code2.PNG)

In the main class,the mapper and the reducer calls are present and the creation of output folders. 
I have implemented this using the dataset provided.

### Input:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/input1.PNG)

### Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/outputnumbers.PNG)

### Input:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/input2.PNG)

### Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/output2.PNG)

## Part 2:

library dependencies in the build.sbt file are added.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%207.13.51%20PM.png)

creating a data frame and load the dataset.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%207.14.06%20PM.png)

Twelve SQL queries on data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.16.55%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.17.03%20PM.png)

Spark RDD's queries and Spark data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.18.51%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.10%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.17%20PM.png)

Schema.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.47%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.56%20PM.png)

Name, country and year.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.03%20PM.png)

Teams qualified and country played by BRAZIL

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.16%20PM.png)

Cities with highest hosted matches.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.24%20PM.png)

World cup victories.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.32%20PM.png)

Finalists in the year 1934

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.49%20PM.png)

Matches help by CAUDRON Raoul (FRA)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.57%20PM.png)

San Siro matches in year.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.08%20PM.png)

Estadio Centenario stadium matches

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.15%20PM.png)

Country and hosted number.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.23%20PM.png)

Stadium and count.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.34%20PM.png)

Player with position GK

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.41%20PM.png)

Name of team, year, stage by Years

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.49%20PM.png)

Away Team Name and their stage by Years, stage and Away Team Name.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.55%20PM.png)

Highest number of goals and other details

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.06%20PM.png)

Winner in 2006 using dataframe

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.17%20PM.png)

Winner in 2006 using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.24%20PM.png)

Italy winners RDD.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.43%20PM.png)

Italy winners all time.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.51%20PM.png)

Italy winners all time Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.58%20PM.png)

Year with qualified teams count is greater than 16 using RDD.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.06%20PM.png)

Year with qualified teams count is greater than 16 using Data frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.13%20PM.png)

Year with qualified teams count is greater than using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.19%20PM.png)

Filtered Output.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.26%20PM.png)

Filtered Output with country name and position.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.35%20PM.png)

Max matches using RDD.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.49%20PM.png)

Max matches using using Data Frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.24.04%20PM.png)

Max matches using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.24.04%20PM.png)


## Part 3:
Objective : Spark Streaming which is used to perform Word-Count on Twitter Data through Spark.
Twitter Data is gather through tweepy package of python. The tweets are collected in A JSON format based on the keyword we specify. Our teammate has done the tweets collection of keyword 'Sports'. 
A developer account is needed and an API is required to collect tweets. 

### Input Code:
![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/2.PNG)

![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/3.PNG)

### Output:
![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/4.PNG)

![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/5.PNG)

![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/6.PNG)

## Part 4:

### Objective:
Graph Theory and processing define relationships different nodes and edges in real world such example is between users and products.Page rank is a an algorithm used to determine these relationships.

DataSet Source  : https://www.kaggle.com/stkbailey/nashville-meetup

A Spark project is created and dataframes are created by performing import operation of edges and metagroups csv files.

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/1.PNG)

Edges and Vertices are created.

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/2.PNG)

### Page rank algorithm:
Page rank is done on 'id'. The ids and their corresponding ranks are displayed. 

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/3.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/4.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/5.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/6.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/7.PNG)

b) Page rank is essential since it provides us with the insights of ranking of vertices in a graph and which vertices have the most edges.







 
