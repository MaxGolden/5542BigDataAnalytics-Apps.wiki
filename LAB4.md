# Welcome to Hongkun Jin LAB4 wiki page
## Team ID: 3-2
### a.Implement linear regression for your project dataset 
(1)The code link is:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab4/Source/MINST_Linear_Regression

(2)We changed our project dataset to the MNIST format(see the part b and e) and then implement the linear regression. The code what we use is based on http://www.xiaoliangbai.com/2017/02/01/tensorflow-applying-linear-regression-on-mnist-dataset

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot_a_b/123.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot_a_b/lr1.jpg)
#### We can get the accuracy which is 0.8 after 100 epochs of training.

### b. Plot training cost using Matplotlib in python. 
#### This is the code about how to use Matplotlib to plot training cost.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot_a_b/plotcode1.jpg)
#### The results of accuracy and cost value.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot_a_b/plot1.jpg)

### c. Implement cross-validation (Optional)

### d. Implement SoftMax Classification for Project Dataset and report accuracy.

### The code link for this part:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab4/Source/JPG-PNG-to-MNIST-NN-Format-master
#### We used the data from our project dataset from other ICP and Lab before.
#### The original dataset is jpg image, for this ICP and Lab4, we have to change them to MNIST.
#### 1.1 The screenshot below is the code how to change the dataset format.


(1) First, we resized the data image to 28x28 and change the format to png.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/1changeimage1.png)
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/change3.png)
#### We can see the image resolution is very bad. And this will influence the accuracy.


(2) Then we used the code to change the resized data image to MNIST format.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/2changeimage2.png)


(3) This is the results what we got.


![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/dataset1.jpg)

#### MNIST data link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab4/Source/MNIST_SOFTMAX/MNIST_data1

#### 1.2 SoftMax and accuracy. 
#### The code link for this part: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/Lab4/Source/MNIST_SOFTMAX

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/mnist1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/mnist2.jpg)

#### Like what I mentioned before since the resolution of 28x28 for the image is low that is why the accuracy is only 0.7.

### e. Visualizations (Tensor Board): training and testing both.
#### We used the terminal to run the code "tensorboard --logdir=J:\AllworksTT\5542TensorFlow\Lab4\MNIST_SOFTMAX\data\mnist_mode\logs" and then open the browser and type "http://DESKTOP-H4M791U:6006"
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard2.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard3.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard4.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard5.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard6.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/Lab4/Documentation/Screenshot/tensorboard7.jpg)

