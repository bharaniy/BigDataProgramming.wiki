# Advanced Map Reduce Algorithm
Implementation of matrix multiplication using map reduce. Map reduce program was written to implement matrix multiplication of a 2 by 3 and 3 by 2 matrices. Which is given in a text file and we are using arrays to implement. 

## Approach:
We installed Intellij for this programming exercise. A new Maven project was created, in it the pom.xml was updated with the given specifications.
A new class called matrixmultiplication.java was created. And the reducer, mapper and main class was added to it. 
We first run the project, upon successful run of the project without any errors, a artifact is created, by File>Project Structure> Artifacts. 
A JAR file is created. 
Hadoop jar command is run by giving the above created jar file and input.txt which contains the matrices which are to be multiplied on.

Java Class:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP3/Documentation/Screen%20Shot%202020-06-17%20at%2012.21.27%20AM.png)

Reducer code:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP3/Documentation/Screen%20Shot%202020-06-17%20at%2012.22.33%20AM.png)

Main Class:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP3/Documentation/Screen%20Shot%202020-06-17%20at%2012.22.40%20AM.png)

Hadoop JAR command in terminal:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP3/Documentation/Screen%20Shot%202020-06-17%20at%2012.24.08%20AM.png)

Output:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP3/Documentation/Screen%20Shot%202020-06-17%20at%2012.24.21%20AM.png)

Output visualization using HUE:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP3/Documentation/Screen%20Shot%202020-06-17%20at%2012.25.04%20AM.png)
