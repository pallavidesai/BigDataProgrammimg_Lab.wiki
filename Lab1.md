# Big Data Programming Lab 1

## Submitted by : Pallavi Desai 

## Objective 

* To implement Map Reduce algorithm for finding Facebook common friends problem and run the Map Reduce job on Apache Hadoop.
* To calculate a total number of occurrences of each term in documents

## Approach 

## Finding Facebook common friends problem

* As this is implemented in map reduce function,this will be divided into map problem and reduce problem 
* The map task reads the input file and it will try to get the input key value pairs
* There will be user defined mapper function to which it will be passes to 
* Reducer will pick up these intermediate values and will be passing the key 

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/1.JPG)

![](https://github.com/pallavidesai/BigDataProgrammimg_Lab/blob/master/Lab1/Docs/2.JPG)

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






