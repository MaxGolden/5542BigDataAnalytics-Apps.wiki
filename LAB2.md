# Welcome to Hongkun Jin LAB2 wiki page

## Part1 Video Annotation
We selected three basketball videos because our project related to the basketball field.


The source code link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab2/part1/Source/part1/Clarifai

Then we inputed the first video:


The first video link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Source/part1/3video/1.mkv


From the Key Frame Detection with using Open IMG, we get two folds which include all frames of the video and mainframe from the video.

Then we used the Annotation for the mainframe. And we get the information as follows.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Documentation/screenshot/video1.jpg)


![2](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Documentation/screenshot/video11.jpg)


and our data file link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Source/part1/Clarifai/video1.data

From above, we can summary that the prediction of this video was precise.
For example, the "Basketball" on the picture and it has a highest possibility of 99.945%;
and we still have the "competition" on the picture and it also has high possibility of 99.645%. etc. 


All in all, this video is about basketball competition in a stadium. And all information included in the prediction.


Let's see the second video


Video link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Source/part1/3video/2.mkv

Used the Key Frame Detection with using Open IMG, we get two folds which include all frames of the video and mainframe from the video.

Then we used the Annotation for the mainframe. And we get the information as follows.
![3](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Documentation/screenshot/video2.jpg)


![4](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Documentation/screenshot/video22.jpg)


and our data file link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Source/part1/Clarifai/video2.data

From above,similarly, we can summary that the prediction of this video was precise.
For example, the "competition" on the picture and it has a highest possibility of 99.683%;
and we still have the "athlete" on the picture and it also has high possibility of 99.034%. etc. 


All in all, this video is also about basketball competition in a stadium. And all information included in the prediction.

Then, let's see the third video


Video link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Source/part1/3video/3.mkv

We used the Key Frame Detection with using Open IMG, we get two folds which include all frames of the video and mainframe from the video.

Then we used the Annotation for the mainframe. And we get the information as follows.
![5](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Documentation/screenshot/video3.jpg)


![6](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Documentation/screenshot/video33.jpg)


and our data file link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part1/Source/part1/Clarifai/video3.data

From above, we can summary that the prediction of this video was precise.
For example, similarly, the "basketball" on the picture and it has a highest possibility of 99.745%;
and we have the "competition" on the picture and it also has high possibility of 99.182%. 
And we have the "athlete" on the picture and it also has high possibility of 99.090%.etc. 

All in all, this video is also about basketball competition in a stadium. And all information included in the prediction.

### Part2 Image Classification
Since the video mainframes from the part 1 are not fit in the classification of part2. So, we decide to use the data from the original folder. Just in order to check our skill of scala spark in these three classification.

The source code link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab2/part2/Source


# Random Tree
First, we used the most of original code which is random tree classification. We changed the image categories and numclasses to 9, then we run the "ResizingImage" and "IPApp" code.

Then we got the output:
matrix output text link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part2/Source/random_tree.txt

The screenshot is:
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part2/Documentation/screenshot/imageRandomtree1.png)

Finally, the accuracy of random tree classification for this data is 15.541%

# Decision Tree
Then we change the code to run the second classification which is decision tree.

The code we revised were:

import org.apache.spark.mllib.tree.DecisionTree


import org.apache.spark.mllib.tree.model.DecisionTreeModel


import org.apache.spark.mllib.util.MLUtils


val model = DecisionTree.trainClassifier(training, numClasses, categoricalFeaturesInfo,
              impurity, maxDepth, maxBins)


val model = DecisionTree.trainClassifier(parsedData, numClasses, categoricalFeaturesInfo, bestimpurity, bestmaxdepth, maxBins)


val nbModel = DecisionTreeModel.load(sc, IPSettings.RANDOM_FOREST_PATH)


val nbModel = DecisionTreeModel.load(sc, IPSettings.RANDOM_FOREST_PATH)


And we got the output:
matrix output text link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part2/Source/decision_tree.txt

The screenshot is:
![2](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part2/Documentation/screenshot/decisionTree.png)


And the accuracy of random tree classification for this data is 14.527%

# Naive Bayes
We changed the code to run naive-Bayes classification.


import org.apache.spark.mllib.util.MLUtils


import org.apache.spark.mllib.classification.{NaiveBayes, NaiveBayesModel}


val model = NaiveBayes.train(training, lambda = 1.0, modelType = "multinomial")


val predictionAndLabel = test.map(p => (model.predict(p.features), p.label))


val accuracy = 1.0 * predictionAndLabel.filter(x => x._1 == x._2).count() / test.count()


val nbModel = NaiveBayesModel.load(sc, IPSettings.RANDOM_FOREST_PATH)


val nbModel = NaiveBayesModel.load(sc, IPSettings.RANDOM_FOREST_PATH)


And we got the output:
matrix output text link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part2/Source/naive_bayes.txt

The screenshot is:
![3](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab2/part2/Documentation/screenshot/Naive_Bayes1.png)


And the accuracy of random tree classification for this data is 11.149%

#### Finally, we can see that the random tree classification is best for data2, and it has the accuracy of 15.541%.




