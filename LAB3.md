# Welcome to Hongkun Jin LAB3 wiki page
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


### Image Classification(Fuzzy)

### Decision Tree


#### Code link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Source/Image_Classification_Fuzzy/CS5542-Tutorial3B-SourceCode/ImageClassification/src/main/scala/ImageClassification_DT.scala


![8](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/1dtfuzzy.jpg)


We can see that the accuracy of this decision tree is 1/3. And we also can see the matrix in the resulting picture we posted.

### Random Forest


#### Code link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Source/Image_Classification_Fuzzy/CS5542-Tutorial3B-SourceCode/ImageClassification/src/main/scala/ImageClassification_RF.scala


![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/2rffuzzy.jpg)


We got the similar accuracy with the decision tree which is 1/3. The matrix is in the picture.

## 2. Android Application using Spark API/Clarifai API 
### I made a video of using all these functions. 

The video link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/androidvideo1.mp4

### Code links:
#### Android Studio Application Code link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/LAB3/Source/Android_Studio_Image_Classification/clarifai-android-starter

#### Image Classification(Fuzzy) code link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Source/Image_Classification_Fuzzy/CS5542-Tutorial3B-SourceCode/ImageClassification/src/main/scala/ImageClassification_DT.scala

https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Source/Image_Classification_Fuzzy/CS5542-Tutorial3B-SourceCode/ImageClassification/src/main/scala/ImageClassification_RF.scala

#### Image Detection using Spark API code link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/LAB3/Source/Image_Detection_Spark_API/image_classification


### Part(1):Image classification/object detection using Clarifei API https://www.clarifai.com/api 
#### Design panel:
![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/11ASmainpage1.jpg)

#### Change the API_key of mine
![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/APIkey.jpg)

This is the main page of the application:

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/3mainpage1.jpg)

Then we can click the button which been showed in the screenshot. And we got next page to select any picture we want.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/4SelectPics1.jpg)

When I finished choosing, the main page will show the detection results by using Clarifai API.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/5result1.jpg)

### Part(2) Image Classification (Fuzzy)

Then we click the buttons "Decision Tree" and "Random Forest", which are the image classification(fuzzy) results we did in last class. From the code, you can see we set the local host which was "192.168.1.183:8081/get_custom"

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/add1.jpg)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/add2.jpg)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/6DTfuzzy1.jpg)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/7RFfuzzy1.jpg)

These two screenshots are the results of DT and RF model by using Spark API.

### Part(3) Image Detection(hard part!)

First step: Set the local server.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/8detection1.jpg)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/9ISSsetting.jpg)

Sorry about the Chinese in the screenshot. This is Microsoft Internet Information Services (IIS) to build local server and let other devices to connect.

Then we can click the button at the bottom of the application. And we got the page like the following.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/add3.jpg)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/10android1.jpg)




