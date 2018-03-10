# Welcome to Hongkun Jin ICP8 wiki page
## Team ID: 3-2

### 1. Implement SoftMax Classification for Project Dataset and report accuracy.
### The code link for this part:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/ICP8/Source/JPG-PNG-to-MNIST-NN-Format-master
#### We used the data from our project dataset from other ICP and Lab before.
#### The original dataset is jpg image, for this ICP and Lab4, we have to change them to MNIST.
#### 1.1 The screenshot below is the code how to change the dataset format.


(1) First, we resized the data image to 28x28 and change the format to png.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/1changeimage1.png)
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/change3.png)
#### We can see the image resolution is very bad. And this will influence the accuracy.


(2) Then we used the code to change the resized data image to MNIST format.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/2changeimage2.png)


(3) This is the results what we got.


![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/dataset1.jpg)

#### MNIST data link:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/ICP8/Source/MNIST_SOFTMAX/MNIST_data1

#### 1.2 SoftMax and accuracy. 
#### The code link for this part: https://github.com/MaxGolden/5542BigDataAnalytics-Apps/tree/master/ICP8/Source/MNIST_SOFTMAX

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/mnist1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/mnist2.jpg)

#### Like what I mentioned before since the resolution of 28x28 for the image is low that is why the accuracy is only 0.7.

### 2. TensorBoard

#### We used the terminal to run the code "tensorboard --logdir=J:\AllworksTT\5542TensorFlow\ICP8\MNIST_SOFTMAX\data\mnist_mode\logs" and then open the browser and type "http://DESKTOP-H4M791U:6006"
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard2.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard3.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard4.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard5.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard6.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP8/Documentation/Screenshot/tensorboard7.jpg)

### 3. Compare the Logistic and Softmax Regression.

Logistic regression is used to solve binary problems and softmax regression is for multiple classifications.

### 4. Explain placeholders and feed_dict.
#### placeholders
The "placeholder" is a value that we'll input when we ask TensorFlow to run a computation. We want to be able to input any number of MNIST images and represent them as floating-point numbers.

#### feed_dict


   for _ in range(1000):


     batch_xs, batch_ys = mnist.train.next_batch(100)


     sess.run(train_step, feed_dict={x: batch_xs, y_: batch_ys})


From the code, we get a "batch" of one hundred random data points from our training set. We run train_step feeding in the batches data to replace the placeholders.


