.# Big Data Programming Lab 1

## Submitted by: Pallavi Desai 

## Contents 

* Objective
* Introduction 
* Approach 
* Output

## Objective 

### Task 3

* Creating a Spark  Data Frame using worldcup data set
* Trying  to  use  all  different Struct Type
* Performing 10 intuitive questions in worldcup Dataset
* Performing any 5 queries in Spark RDD’s and Spark Data Frames
* Comparing the results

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

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/map.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/reduce.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/main.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/pyo.jpeg)

## Output

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/1.jpeg)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab2/docs/Task1/1o.jpeg)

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
