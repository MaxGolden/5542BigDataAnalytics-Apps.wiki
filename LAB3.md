# Welcome to Hongkun Jin LAB2 wiki page
#### Team ID: 3-2

## 1. Spark Programming
Write a spark program for the following Machine Learning Task.   
Use the project dataset for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained. 

This part is the same as the ICP6, we used our project dataset for Image Classification.

### Dataset:

The training data we use for this ICP is a two-points video from our project dataset. It has 15 seconds and the keyframes we use are running, bunk and standing. 

The training video link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/basketball1.mkv

These are the training keyframes.



![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/training_and_test_pic/1.jpg)
![2](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/training_and_test_pic/2.jpg)
![3](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/training_and_test_pic/3.jpg)


These are the test data from other videos:


![4](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/training_and_test_pic/1running.jpg)
![5](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/training_and_test_pic/2dunk.jpg)
![6](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/training_and_test_pic/3Standing.jpg)


### FeatureExtraction
#### Code link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Source/CS5542-Tutorial3B-SourceCode/FeatureExtraction/src/main/java/ObjectFeatureExtraction.java


![7](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/featureExtract1.jpg)

For test data pictures and we got 3 test features: running, dunk and standing.

### Detection


#### Code link:https:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Source/CS5542-Tutorial3B-SourceCode/FeatureExtraction/src/main/java/ObjectDetection.java


![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/trainingFeatures.jpg)


![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/detect1.jpg)
![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/detect2.jpg)
![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/detect3.jpg)

We trained the video and we got the features, in the meantime, we still got the video detection from keyframes. 


### Image Classification

### Decision Tree


#### Code link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Source/CS5542-Tutorial3B-SourceCode/ImageClassification/src/main/scala/ImageClassification_DT.scala


![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/imageclassifcation1.jpg)

![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/accuracy1.jpg)

We can see that the accuracy of this decision tree is 1/3. And we also can see the matrix in the resulting picture we posted.

### Random Forest


#### Code link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Source/CS5542-Tutorial3B-SourceCode/ImageClassification/src/main/scala/ImageClassification_RF.scala



![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/ic2.jpg)

![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP6/Documentation/Screenshots/accuracy2.jpg)

We got the similar accuracy with the decision tree which is 1/3. The matrix is in the picture.

## 2. Android Application using Spark API/Clarifai API 

