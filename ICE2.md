# Welcome to Hongkun Jin ICE2(ICP2) wiki page
## Code 
1. Source Code Link： https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/ICE2/Source


2. Code 

import org.apache.spark.{SparkConf, SparkContext}

object SparkWordCount {

  def main(args: Array[String]) {

    System.setProperty("hadoop.home.dir","/home/max/Downloads/")

    val sparkConf = new SparkConf().setAppName("SparkWordCount").setMaster("local[*]")

    val sc=new SparkContext(sparkConf)

    val input=sc.textFile("input")

    val fm1=input.flatMap(line=>line.split(" ")) //transformation: Use “ ” to separate words

    val fm2=fm1.map(word=>(word, word.take(1)))  //transformation and action: To make every word a new row and use their first character as second row

    val fm3=fm2.map(f => (f._2, f._1))           //transformation: Change the order of rows

    val fm4=fm3.reduceByKey(_+","+_)             //action: Use reduceByKey set key-value

    fm4.foreach(println(_))                      //action: Print on current page
    fm4.saveAsTextFile("output")                 //action: Save as a file
    }

}

### Screenshot of this assignment ICE2
**input**

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICE2/Documentation/imageWord/word4.png)
**OutputFile1**

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICE2/Documentation/imageWord/word2.png)
**OutputFile2**

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICE2/Documentation/imageWord/word3.png)
**Println()**

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICE2/Documentation/imageWord/word1.png)