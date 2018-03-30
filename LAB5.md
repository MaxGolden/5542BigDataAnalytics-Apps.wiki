# Welcome to Hongkun Jin LAB5 wiki page
## Team ID: 3-2
### a. Use CNN for your project dataset
#### The code link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Source/MNIST_CNN/MNIST_CNN/CNNmodel.py
#### In order to use CNN model with our dataset, we changed the image dataset format to MNIST.
#### The optimizer we use is Adam and the filter size is 32, 64 and 1024.

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/CNN2.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/CNN.jpg)

#### The accuracy is 0.888889 for CNN model

#### TensorBoard
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/TensorBoard1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/TensorBoard2.jpg)

### b. Use Inception Model on your dataset 

#### 1. Retrain
The code link is: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Source/Inception/RetrainInceptionFinalLayer/retrain.py

#### Our dataset has 4 categories and The iteration is 500

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/inception1.jpg)
#### The final test accuracy is 75%

#### 2. Image Label
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/imageLabel1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/21.jpg)

#### For this picture we select from dunks category. The results of the ImageLabel are:
dunks 0.72675


freethrows 0.14613


tapping 0.07792


shooting 0.04919

### c. Use FLASK for creating Web Application for your dataset

#### The code link for this part: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Source/Flask/tensorflow-cnn-web/label_image.py
#### We changed the index.html and move inception outputs to the folders.Then we got the results

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/flaskcode1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab5/Documentation/Screenshot/flask1.jpg)


