# GraphX & Graph Frame

GraphFrames Overview GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. GraphX is to RDDs as GraphFrames are to DataFrames. GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users).

## Dependencies Required:
Required dependency Graphx, GraphFrame

### Approach:
Import the dataset. Import the dataset as a csv file and create data frames directly on import, then create graph out of the data frame created


Schema:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/station_schema.PNG)

![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/train_schema.PNG)

Concatenate chunks into list & convert to DataFrame
I performed concatenation of two columns named 'lat','lan' from the Stations dataframe.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/dockcountnconcat.PNG)

Remove duplicates:
The 'distinct' command is used to check for any duplicate values in the dataframes.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/dockcountnconcat.PNG)

Name Columns, Output DataFrame, Create vertices:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/verticesnedges.PNG)

Show some vertices:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/verticesnedges.PNG)

Degree In and Out:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/degreeinout.PNG)

Motif Findings:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/SICP%205/Documentation/motifs.PNG)

