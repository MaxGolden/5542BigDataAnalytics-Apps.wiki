# Welcome to Hongkun Jin LAB6 wiki page
#### Team ID: 3-2

## 1. Image classification (fuzzy) and object detection through the Spark API
This part is the same as the ICP3

### 1.1 Image classification (fuzzy)
## 2. Android Application using Spark API/Clarifai API 

### Code links:
#### Android Studio Application Code link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab6/Source/AndroidApplication/clarifai-android-starter

#### Image Classification(Fuzzy) code link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Source/Fuzzy/ImageClassification/src/main/scala/ImageClassification_DT.scala

https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Source/Fuzzy/ImageClassification/src/main/scala/ImageClassification_RF.scala

### Part(1):Image classification/object detection using Clarifei API https://www.clarifai.com/api 
#### Design panel:
![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/11ASmainpage1.jpg)

#### Change the API_key of mine
![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/APIkey.jpg)

This is the main page of the application:

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/main1.png)

Then we can click the button which been showed in the screenshot. And we got next page to select any picture we want.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/LAB3/Documentation/Screenshot/4SelectPics1.jpg)

When I finished choosing, the main page will show the detection results by using Clarifai API.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/Main2.png)

### Part(2) Image Classification (Fuzzy)

Then we click the buttons "Decision Tree" and "Random Forest", which are the image classification(fuzzy) results we did in last class. From the code, you can see we set the local host which was "192.168.1.183:8081/get_custom"

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/DTRFDLASK1.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/DT1.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/RF1.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/DT3.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/RF3.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/DT2.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/RF2.png)

These two screenshots are the results of DT and RF model by using Spark API.

## 2. TensorFlow Server REST API & Web Client by using FLASK

#### Code link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab6/Source/Flask/tensorflow-cnn-web


First step: Set the local server.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/Flask1.png)

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/Flask2.png)

Then we can click the button at the bottom of the application. And we got the page like the following.

![9](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab6/Documentation/Screenshot/Flask3.png)

## 3. Image Classification using Tensorflow Lite
### For this part, I use many different versions for the TensorFlow Lite, and there is always have the error(INSTALL_FAILED_NO_MATCHING_ABIS: Failed to extract native libraries, res=-113) happened. I searched this issue and it was because the android device I used is based on x86, however the TensorFlow lite application is based on the arm64-v8a. Then I have to use arm monitor to use the tensorFlow lite. Then my CPU is not from INTEL, it is a AMD CPU, so, I cannot use the Android Studio device monitor. That is the reason I did not finish the part3.

### TensorFlow Lite Demo link:
https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab6/Source/TensorFlow_lite/tensorflowlite-demo
