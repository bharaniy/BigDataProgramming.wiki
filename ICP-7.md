# CASSANDRA

* It is an open source and  developed Database management  systemthat has  the  ability  to handle very  vast  data.
* The  data  can  be distributed  over servers;  the  main  importance  of the Cassandra  is to provide service  which  has  no failure  point.
* Cassandra  can  operate  strongly  on multiple data  centres  which  are distributed  over  the World,  along with replication  which  gives  the Cassandra  the ability  to operate on low latency  servers.
* Cassandra  is used in “NetFlix, eBay, Twitter,  Reddit and Many more”.

## Objective:
Installation of Cassandra and creation of keyspace. Creation of tables using the keyspace and executing queries.
Created a keyspace with the name 'cs'. Using that keyspace, created table called emp and loaded data into the table.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/create_keyspace.PNG)

1) List the empID,ename,jobtitle,and hiredate of employee from the employee table:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/1.PNG)

2)List the name,salary of the employees who are clerks:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/2.PNG)

There was no data pertaining to clerks so i queried with manager instead.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/2_manager.PNG)

3)List the name,job,salary of every employee joined on ‘february,18,2000’:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/3.PNG)

4)List name and annual salary of all the employees:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/4.PNG)

5)Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/5.PNG)

Bonus:
1)Write a query that displays last names with first letter capitalized and all other letters in lowercase and length of lastnames whose lastnames start with J, G or S:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/bonus_1.PNG)

2)Import any data from the given data set and apply any commands like above:
Created table books from books_entries dataset
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/books_create.PNG)

1)Display book_id, title, publisher and publishing date from books:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/books_1.PNG)

2)Display title, author from books where publisher is 'penguin':
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/books_2.PNG)

3)Display the records with title, author, publisher, category from books where pub_date='2014-09-30':
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/books_3.PNG)

4)Display the records with title, publisher from books:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/books_4.PNG)

5)Display the records with title, author, category, publisher from books where number_pages=500:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%207/Documentation/books_5.PNG)