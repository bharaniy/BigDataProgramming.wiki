# Project Based Exam 2

### Team Members:
Bharani Yellanki
Aneesh Anne
Sahithya Gadde
Bhavya sri 

Apache Spark: It is an open-source distributed general-purpose cluster-computing framework. Spark is mainly used for programming entire clusters with implicit data parallelism and fault tolerance. It was developed at the University of California, Berkeley's AMPLab.

## Part 1:

### Objective:
Implemention of MapReduce algorithm to find Facebook common friends and run the MapReduce job on Apache Spark:
This was implemented in Pycharm IDE using Pyspark libraries. A python project using Conda environment was created. The input files were added into the project. 
The required packages were imported. A python class called mutualfriends was created. 

### Approach:
Let us consider the input to be as "A -> B C, B -> A C E, C -> A D, D -> A B E, E -> B C D". 
In the mapper part, we find the mutual friends of 2 people, for example of A and D, the mutual friends are B. This is the output of mapper part. In the reducer part, we group them on the mutual pair keys and then reduces them to output the friends list.

In the mapper class, all the lines of the input file will be split and the main person will be the key and the persons friends will be the rest of the variable.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/Code1.PNG)

In the reducer class, the output from the mapper is which is key value pairs will be put together and when we search for mutual friends, we get the reduced output.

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






 
