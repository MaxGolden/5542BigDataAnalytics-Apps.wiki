# Welcome to Hongkun Jin LAB1 wiki page
## Lab-1-Movie Rating Code
1. The source code link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab1/Source

2. The code

object SparkWordCount {

 def main(args: Array[String]) {

   val sparkConf = new SparkConf().setAppName("LAB1").setMaster("local[*]")

   val sc = new SparkContext(sparkConf)

   val input = sc.textFile("u.data")  // Input the 100000 movie rating data

   val rep = input.map(line =>line.replace('\t', ',')) // Replace all the TABs in the data to comma

   val newdata1 = rep.map(line=>(line.split(",")(0),1))  //Select the first row we need (for User ID) and make every line label number

   val output = newdata1.reduceByKey(_ + _).filter(x=> x._2.toInt > 25) // Use filter to show the users who rated over 25 items

   output.saveAsTextFile("output")  // Output the file
 }
}



### Screenshot
1. This screenshot is some data from U.Data (Original data file)
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab1/Documentation/screenshot/ori1.png)

2 This is the output screenshot which includes user ID and how many items they rated.
![2](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab1/Documentation/screenshot/output2.png)

3 This is a screenshot of scala code
![3](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab1/Documentation/screenshot/code1.png)
