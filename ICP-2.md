# Hadoop MapReduce and Hadoop Distributed File System 


### Approach:
* A java project was created to implement MapReduce functionality, where external JARs file of Hadoop and client were added. 
* A class WordCount was created with the necessary code, the project after resolving the errors was exported as a JAR file. 
* A directory was created using the -mkdir command, called input. The file on which the MapReduce i.e the word count was to be performed on is present. It was added to the folder from the local system using -put command. 
* Map reduce function was impleneted using the command-
hadoop jar /location/of/jar classname /input/filename output 
* The output of the function is stored in the output folder. 
* The end results were visualized using HUE.

### 1. Counting the frequency of words in the given input with MapReduce algorithm:
The given input file was sample.txt.

Java Program:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP2/Documentation/wordcount_java.PNG)

Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP2/Documentation/output.PNG)

### 2. Counting the frequency of words in given text file that starts with letter ‘a’

Java Program:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP2/Documentation/java_witha.PNG)

Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP2/Documentation/output_a.PNG)

### Bonus Question: Determine the prime number in input and print number only once

Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP2/Documentation/primes.PNG)