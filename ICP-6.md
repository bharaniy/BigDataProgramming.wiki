# LUCENE, SOLR

Solr runs on the Lucene and we run the query inside the Solr and upload the documents.

Films Dataset:
Create the directory and collection in the terminal for Solr, after creating a collection, add document. I have added the document in csv format. 
The columns in my dataset were added to schema.xml. Under query, queries were run.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/1_list.PNG)

*Keyword search for the word 'Jeeva' 👍 

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/1_keyword.PNG)

* Based on range (B to Big):

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/1_range.PNG)

* Wildcard Searches: Solr’s standard query parser supports single and multiple character wildcard searches within single terms. Wildcard characters can be applied to single terms, but not to search phrases.
Here we're searching for Aa*u, the output result will be the films with the names matching the starting and ending letters in the search query.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/1_wildcard.PNG)

* Fuzzy Search:
Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match.
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/1_fuzzy.PNG)

Books Dataset:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/2_create.PNG)

* Proximity:
A proximity search looks for terms that are within a specific distance from one another.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/2_proximity.PNG)

* Fuzzy:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/2_fuzzysearch.PNG)

* ID search:
Based on the range specified of ID
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/2_idsearch.PNG)

* Pattern match:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/2_patternmatch.PNG)

* Operative query:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/ICP%206/Documentation/2_booleannotquery.PNG)
