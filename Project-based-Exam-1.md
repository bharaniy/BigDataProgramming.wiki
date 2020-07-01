# Project based Exam -1, Big Data Programming
## Hadoop

### Question 1) Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop.



### Question 2) Implement MapReduce algorithm to perform analysis on YouTube dataset. Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube, who uploaded the most number of videos.

Firstly, an directory in hadoop was created using the -mkdir command, called 'input'. We put the input dataset in that folder using the -put command. 
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/put_youtube.PNG)
The dataset contains the following columns:

* Column 1: Video ID of 11 characters.
* Column 2: Uploader of the video.
* Column 3: Interval between the day of establishment of Youtube and the date of uploading of the video.
* Column 4: Category of the video.
* Column 5: Length of the video.
* Column 6: Number of views for the video.
* Column 7: Rating on the video.
* Column 8: Number of ratings given for the video.
* Column 9: Number of comments done on the videos.
* Column 10: Related video IDs with the uploaded video.

A java project was created, during which external JARs of Hadoop and client were added to the project. 

### Top 5 categories with maximum number of videos uploaded:
A class called youtube1 was created to implement the above functionality.
Mapper class:
We take the tab separated data, and map each category to value of 1. The records without the required category field were filtered out. 

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/2_mapper.PNG)

Reducer class:
A dynamic array list was created and the function is to add on to the list for the specified category. The total number of videos in the same category were counted, and then category and count were added to the list in order with addToArrayList method. If the number of items in list were less than 5, new item was added else, the category with the least amount of videos was replaced with the new entry. 

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/2_redcuer.PNG)

### Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/hue_output1.PNG)
### Top 10 rated videos:

A class called youtube2 was created to implement the Map Reduce functionality. 
In the youtube2 class, it had a mapper class, a reducer class and a main class. 

Mapper Class:
In the mapper class, we map video ID which is our unique identifier to the value which is rating and passed on to the reducer. Any row without a rating was not passed to the reducer.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/1_reducer.PNG)

In the reducer class, we calculate the sum of the ratings. We get the rating from the value for each video and if the list has less than 10 videos in it, add it to the list, or add the video to the list if it has a higher value of rating than the video with the lowest value of rating while removing the latter rated and sort the videos. 

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/1_reducer.PNG)

The main class calls these both classes. 

The project was then compiled into a JAR file and was executed using the hadoop jar command.

## Output:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/output2.PNG)

Visualizing the output using HUE:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/top10videos_hue.PNG)

### Question 3)




