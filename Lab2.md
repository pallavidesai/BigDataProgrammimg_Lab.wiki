# BigData Programming Lab 2

## Submitted by: Pallavi Desai 

## Contents 

* Objective
* Introduction 
* Approach 
* Output

## Objective 

* Finding  Facebook  common  friends using MapReduce 
* When a person visits someone's profile, a person can see a list of friends that he/she have in common
* Creating a Spark  Data Frame using worldcup data set
* Trying  to  use  all  different Struct Type
* Performing 10 intuitive questions in worldcup Dataset
* Performing any 5 queries in Spark RDD’s and Spark Data Frames
* Comparing the results
* Performing Word-Count on Twitter Streaming Data using Spark
* Performing Page Rank

## Introduction 

# Task 1

## Approach 

* Facebook has a list of friends
* Friends are bi-directional thing on Facebook
* Space is not the issue since they also have lots of disk space and they serve hundreds of millions of requests every day.    
* When a person visits someone's profile, a person can see a list of friends that he/she have in common. 
* I am going to use MapReduce so that I can calculate everyone's common friends once a day and store those results. 

## Input 

* First string mentioned in the text file is the id of a person 
* Second string which is followed by space means that person with that ID is friend of former person  
* Take an example 

* **0 1**
* This means that ID 0 and ID 1 are friends 

* **0 2**
* This means that ID 0 and ID 2 are friends 

* **1 2**
* This means that ID 1 and ID 2 are friends 

## Map Phase 

* This phase input is read and flatmapped string is sent to map function 
* Map function goes through all lines and in for loop it will append each person's friend followed by space 
* For example 

**'0' '1 2'*** 
**'1' '2'**

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/map.JPG)

## Reduce Phase 

* This phase key and value pair is sent to the reduce function 
* Reduce function will map each combination of friends to their mutual friends 
* For example 

* **'01' '2'**

* This means that 0 and  have 2 in common 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/reduce.JPG)

## Main

* Main function is calling appropriate Map and Reduce functions
* It will load the text file and call functions and write back to the text file 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/main.JPG)

## Output 

* This is the text files that contains mutual friends list
* For example 

* **'01' '2'**

* This means that 0 and  have 2 in common 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/1.jpeg)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/1o.jpeg)

* When i run python file, output files is created as shown below

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/pyo.JPG)

# Task 2

## Approach 

### Query 1 : Filter football matches that held in Pocitos Stadium

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/1c.JPG)

### Query 2 : Display all Group 1 matches

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/2c.JPG)

### Query 3 : All the times USA was in Group 1 Stage 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/3c.JPG)

### Query 4 : Describing mean, max, min of the Home_Team_Goals

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/4c.JPG)

### Query 5 : Sum of home goals scored and grouped by home team country 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/5c.JPG)

### Query 6 : Count the total no. of matches played in 2010

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/6c.JPG)

### Query 7 : pairing stage wise matches with Away_Team

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/7c.JPG)

### Query 8 : Display the max Home goals scored year wise

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/8c.JPG)

### Query 9 : Display the Min Home goals scored in each Stadium

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/9c.JPG)

### Query 10 : Sum of home goals scored in each phase stage

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/10c.JPG)

## Output

### Query 1 : Filter football matches that held in Pocitos Stadium

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/1.JPG)

### Query 2 : Display all Group 1 matches

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/2.JPG)

### Query 3 : All the times USA was in Group 1 Stage 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/3.JPG)

### Query 4 : Describing mean, max, min of the Home_Team_Goals

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/4.JPG)

### Query 5 : Sum of home goals scored and grouped by home team country 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/5.JPG)

### Query 6 : Count the total no. of matches played in 2010

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/6.JPG)

### Query 7 : pairing stage wise matches with Away_Team

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/7.JPG)

### Query 8 : Display the max Home goals scored year wise

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/8.JPG)

### Query 9 : Display the Min Home goals scored in each Stadium

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/9.JPG)

### Query 10 : Sum of home goals scored in each phase stage

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2/10.JPG)

# Task 2.1 - Queries in RDD and Dataframes 

# Differences observed while executing RDD and Dataframe queries

## Observation 1

* DataFrames are just collection of Datasets that are render as custom view that are structured
* Hence are very easy to read and understand 
* Whereas RDD are semi-structured format which are in fprm of JSON which may be conviniet for smaller dataset but definetlt isnt a great idea for huge dataset 

## Observation 2

* When I was executing my RDD queries I did not know a syntax error until runtime which was very inconvenient for me.
* But on the other hand in the DataFrames I was able to  catch errors at compile time which was very easy for me and made my coding easier
* Anyways Dataframe also did not detect a non-existing column name until runtime.
* But this isnt the case in RDDs

## Observation 3

* Almost everyone, especially me is so much familiar with structured data viewing and processing data.
* Be it columnar manner or accessing specific attributes within an object. 
* Dataframes are hence can say feels so familiar unlike RDDs.


## Approach : 

### Query 1: Each year with its highest goal scored

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/1c.PNG)

### Query 2: Display of the matche playedis equal to highest match played

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/2c.PNG)

### Query 3: Matches that are played in England

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/3c.PNG)

### Query 4: Details of matches held in England, USA and France

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/4c.PNG)

### Query 5: Details of Runnersup country 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/5c.PNG)

## Visually representing those observations in Output

### Query 1: Each year with its highest goal scored

### RDD
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/1r.PNG)

### Dataframes
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/1.PNG)

### Query 2: Display of the matche playedis equal to highest match played

### RDD
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/2r.PNG)

### Dataframes
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/2.PNG)

### Query 3: Matches that are played in England

### RDD
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/3r.PNG)

### Dataframes
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/3.PNG)

### Query 4: Details of matches held in England, USA and France

### RDD
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/4r.PNG)

### Dataframes
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/4.PNG)

### Query 5: Details of Runnersup country 

### RDD
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/5r.PNG)

### Dataframes
![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task2.1/5.PNG)

# Task 3 - Spark Streaming Task 

## Prerequisites 

* “tweepy” Package which we found on a Python Twitter developer site.
* Twitter developer credentials to quickly grab the Twitter stream
* The json.loads() method to find that “lang” key in the JSON version of the tweet.

## Approach 

* Step 1: Hooking up Apache Spark Streaming to an incoming Twitter Stream

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task3/key.jpeg)

* Step 2: Filtering the stream for keywords.
* Step 3: Capturing the tweets and filtering them by a specific tags 
Here I have used folowing key words
1. KCDC
2. Kansas 
3. Meme
4. Area51



* Step 4: Next step is to parse the incoming JSON and filtered using key lookup for key words used and checked for existence of those key words 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task3/json.jpeg)

* Step 5: Writing that final filtered stream out to the console 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task3/main.jpeg)

* Running that TweetRead.py shown above first
* It just waits on localhost:5555 until the next script runs 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task3/9999.jpeg)

* Running the next Python script we saved as twitter.py

## Output 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task3/stream.jpeg)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task3/wc.jpeg)

# Task 4

### Stating importance of using graphx on the chosen dataset

#  Dataset Chosen: Nashville Dataset 

### Group-edge CSV : Edge list for constructing a group-to-group graph. Weights represent shared members between groups
### meta-groups.CSV : Information for each group, including name and category. 
group_id can serve as index. 

* I have taken group id as vertex
* And I have taken group 1 and group 2 as source and destination for edges 

* Importance of using graphx is given the edge src and dst, we are going to find how assosiated is one group to another.
* There is a field called weight which determines that, group 1 and group 2 are the columns that we consider as source and destination.

### Creating Graph

### Edge

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/edge.JPG)

### Vertices

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/ver.JPG)


### Creation of edge and vertices 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/e.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/v.JPG)

### Performimg pagerank 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/cre.JPG)

### Output 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/PagrRankOutput.JPG)

### Edge Pagerank

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task4/PagrRankOutput1.JPG)

## References 

* [https://www.kaggle.com/stkbailey/nashville-meetup/downloads/nashville-meetup.zip/5#group-edges.csv](https://www.kaggle.com/stkbailey/nashville-meetup/downloads/nashville-meetup.zip/5#group-edges.csv)

* [https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/](https://www.linkedin.com/pulse/apache-spark-streaming-twitter-python-laurent-weichberger/)

* [https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv](https://www.kaggle.com/abecklas/fifa-world-cup#WorldCupMatches.csv)

* [https://snap.stanford.edu/data/egonets-Facebook.html](https://snap.stanford.edu/data/egonets-Facebook.html)








