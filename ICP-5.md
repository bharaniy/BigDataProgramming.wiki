# Sqoop- import and export tables from relational databases

Import and export mySQL Tables to HDFS using sqoop
Create Hive Tables through HQL Script and import and export tables to Relational Databases using sqoop
Perform three queries from the given text file present in the system

### Tools used for implementation:
Sqoop is designed for transferring bulk data between hadoop and relational databases and also imports and exports data from external databases into hdfs and hadoop to external structured databases. Dataset here is used for the wordcount, statistics of data and identifying patterns using regular expressions. Here we use mysql,hive and sqoop.

### Objective 1:
In this we first start mysql and create a table and put data in it and using the import statement all the data are transferred from mysql to hdfs. Then again create a table with the same parameters on mysql and do not put any data, we will use the export command to transfer the data from hdfs to mysql.Now you can view the table with the data in mysql.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/1_mysql.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/1.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/1_export_newtable.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/1_hdfstomysql.PNG)

### Objective 2:
In this approach we do as the above one but the data is been tranferred between mysql and hive using import and export commands. 
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/hive_createtable.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/exportingtohive_3.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/fromhive.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/export_success.PNG)

### Objective 3:
In this I have used the text file already present in the system that is shakespear.txt file. In this we load the data into mysql and then it is imported into hive
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/3_hiveshowtables.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/3_myslqtable.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/3_analyze.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/3_wc.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/3_wc1.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%205/Documentation/3_pattern.PNG)