# Welcome to Hongkun Jin LAB1 wiki page
## Lab-1-Movie Rating Code
1. The source code link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab1/Source

2. The code

import org.apache.spark.{SparkConf, SparkContext}

import scala.reflect.io.File

object SparkWordCount {

 def main(args: Array[String]) {

   val sparkConf = new SparkConf().setAppName("LAB1").setMaster("local[*]")

   val sc = new SparkContext(sparkConf)

   val input = sc.textFile("u.data")  // Input the 100000 movie rating data

   val rep = input.map(line =>line.replace('\t', ',')) // Replace all the TABs in the data to comma

   val newdata = rep.map(line=>(line.split(",")(1),line.split(",")(0))).cache()  //Select the first two rows we need (for User ID, Item ID)

   val output = newdata.filter(x=> x._2.toInt > 25) // Use filter to show the ItemID which more than 25

   output.saveAsTextFile("output")  // Output the file

 }

}

### Screenshot
1. This screenshot is some data from U.Data (Original data file)
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab1/Documentation/screenshot/ori1.png)

2 This is the output with same lines to screenshot 1. And there is perfect output which did not show the line99955 in output file.
![2](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab1/Documentation/screenshot/output1.png)

3 This is a screenshot of scala code
![3](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab1/Documentation/screenshot/code.png)
