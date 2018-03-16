# Welcome to Hongkun Jin ICP9 wiki page
## Team ID: 3-2

### Write a Tensor Flow program for the following Task. Implement CNN model for the given MNIST data.

### 1. Train CNN model using different optimizers and compare their results.
### The code link for this part:https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Source/MNIST_CNN/MNIST_CNN/CNNmodel.py

#### 1.1 AdamOptimizer
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/4Adam1.jpg)
#### The original training optimizer and the results what we got.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/1start1.jpg)
#### The accuracy for this one was 0.9427
#### And these are the TensorBoard for this optimizer.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/2startT1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/3startT2.jpg)
#### 1.2 AdagradOptimizer
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/5Adagrad1.jpg)

#### The results
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/6scound1.jpg)
#### The accuracy for this one was 0.8938 which is lower than the AdamOptimizer.
#### And these are the TensorBoard for the AdagradOptimizer.

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/7secondT1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/8Adagrad2.jpg)

#### 1.3 GradientDescentOptimizer
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/9third1.jpg)

#### The results
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/10third2.jpg)
#### The accuracy for this one was only 0.1135 which means very bad for using this optimizer. So, this optimizer is not suiting for this data.
#### And this is the TensorBoard for it.

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/11thirdT1.jpg)

### 2. Change the configuration of the CNN model. Use filter size 16,36 and 128. Report the results.
#### I changed the code for creating new filter size for CNN model training. However we still used the AdamOptimizer.
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/14Adam1.jpg)

![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/12forth1.jpg)

#### And we can see the accuracy is 0.901 which is lower than the original CNN configuration.
#### TensorBoard
![1](https://github.com/MaxGolden/5542BigDataAnalytics-Apps/blob/master/ICP9/Documentation/Screentshot/13forthT1.jpg)

### 3. Show the tensor board of the tasks
#### The TensorBoard already showed above.

### Thanks!