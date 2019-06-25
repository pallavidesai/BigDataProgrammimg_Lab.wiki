# Big Data Programming Lab 1

## Submitted by : Pallavi Desai 

## Objective 

* To implement Map Reduce algorithm for finding Facebook common friends problem and run the Map Reduce job on Apache Hadoop.
* To calculate a total number of occurrences of each term in documents
* Creating a Hive Table and utilizing built in functions and executing queries 
* Creating a Solr Collection and then including Field Types and then executing queries in it 


## Approach 

## Finding Facebook common friends problem

* As this is implemented in map reduce function,this will be divided into map problem and reduce problem 
* The map task reads the input file and it will try to get the input key value pairs
* There will be user defined mapper function to which it will be passes to 
* Reducer will pick up these intermediate values and will be passing the key 

For example : This is what is fed to the mapper function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/1.JPG)

This will be the output of reducer function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/2..JPG)

### Code Explanation 

### Mapper Function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Fmap.JPG)

### Reducer Function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Freduce.JPG)

### Main Function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Fmain.JPG)

## Input /Output

### Input File

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Input.JPG)

### Output File 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Output.JPG)

## Counting and Summing

* There are 2 documents where each document is a set of terms. 
* We are calculating total number of occurrences of each term in all documents. 
* There will be a log file which is kept to keep records and it contains a response time 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/3.JPG)

### Code Explanation 

### Mapper Function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Cmap.JPG)

### Reducer Function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Creduce.JPG)

### Main Function 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Cmain.JPG)

## Input /Output

### Input File

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Input1.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Input2.JPG)

### Output File 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Output1.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/Output2.JPG)

## Use Case 2 : Hive 

### Creating Hive table and performing queries on super heroes data set:

### Creating the table 

### Populate the table 

### Query 1 : Get heroes list that does DC publisher 
### select name from hero where publisher LIKE 'DC%' LIMIT;

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery1R.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery1.JPG)

### Query 2 : Short, tall and too tall categorizing based on height 
### select name, CASE WHEN height BETWEEN -100 AND 10 THEN 'average' WHEN height BETWEEN 11 AND 100 THEN 'over_height' WHEN height BETWEEN 200 AND 300 THEN 'tall' ELSE 'Bamboo' END AS name,height from super_hero LIMIT 5;

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery2.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery2R.JPG)

### Query 3: Getting average weight of hero s that have yellow colored eye
### select avg(weight) from hero where eye_color ="yellow";

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery3.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery3R.JPG)

### Query 4 : Selecting the tallest super hero
### select max(height) from hero;

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery4.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery4R.JPG)

### Query 5 : Counting number of heroes that have good alignment
### select 'alignment',count(*) from hero where alignment = 'good';

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery5.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery5R.JPG)

### Query 6 : Count of members in each race
### select race,count(*) from hero group by race;

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery6.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery6R.JPG)

### Query 7 : DC hero who is blonde 
### Select name,hair_color from hero where publisher LIKE "DC%" and hair_color = "Blond";

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery7.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery7R.JPG)

### Query 8: Publisher along with their hero count 
### select publisher , count(*) from hero group by publisher;

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery8.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery8R.JPG)

### Query 9 : Concatinating eye color and hair color 
### select name,concat(eye_color," ",hair_color) hair_color from super_hero LIMIT 5;

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery9.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery9R.JPG)

### Query 10: Selecting average weight of DC heroes 
### select avg(weight) from hero where publisher LIKE "DC%";

### Execution

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery10.JPG)

### Result

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/hQuery10R.JPG)

## Solr Query Execution

### Query 1 : Hero whose height is equal and greater than 191.0

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery1.JPG)

### Query 2 : Heroes who is female and Publisher "Marvel Studio"

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery2.JPG)

### Query 3 : Heroes who's hair is No Hair and Eye Color is blue

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery3.JPG)
 
### Query 4 : Count of Heroes whose race is Human  

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery4.JPG)

### Query 5 : Count of Heroes whose Race is Human & Publisher is Marvel Comics

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery5.JPG)

### Query 6 : Facet Query with race equal to Human 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery6.JPG)

### Query 7 : Female hero with bald head 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery7.JPG)

### Query 8 : Height range of 55 to 75

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery8.JPG)

### Query 9 : Facet with gender is female 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery9.JPG)

### Query 10 : Female Hero with weight between 100 to 200

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/sQuery10.JPG)





 















