## INTRODUCTION
The purpose of this directory was to gain some practice and experience in using Keras before jumping immediately into my kaggle competition. I decided to take the MNIST data and build two seperate scripts to classify the handwritten digit dataset. All the code for this wiki-page can be found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Keras_Practice): 

In both scripts I used a sequential model and added more layers to my model as I saw fit.

### Keras_NN.py 

This script creates a simple neural network to classify the MNIST dataset. As an extension I added an extra hidden layer to observe the results. The parameters of the network were as follows: 

* First Layer = 784 Input Nodes, one node corresponding to each feature. The activation function for this layer was the sigmoid activation function. The input size was all 60000 images from the training set

* Second Layer = 100 hidden nodes, the activation function for each node here was a sigmoid function

* Third Layer = 100 hidden nodes, sigmoid activation function

* Fourth Layer = 10 nodes, this was our output layer and used a softmax activation function to classify inputs into one of 10 possible digits.

When processing this job, an accuracy of mid-90s was achieved (~93%).

### Keras_CNN.py 

In this script I created a Convolutional Neural Network using Keras. Now I will detail the parameters of my classification model:

Rectified Linear Unit Activation Function: ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/bb2c32931fad595832c8e66f2f73760ebcbc0096)

The activation function is defined as the positive part of this argument

* First Layer: I implemented 2D convolving of the entire training set. I convolved (5,5) feature regions of each image with a 1 pixel stepping increment and outputted 32 features. The activation function used here was a Rectified Linear Unit (RELU) activation function. Information about it can be found [here](https://en.wikipedia.org/wiki/Rectifier_(neural_networks)):

* Second Layer: I then pooled over these 32 features using 2x2 pooling regions and a 2 pixel step.

I repeated 2D convolution and pooling 

* Third Layer: maintained convolution size of (5,5) feature regions with a 1 pixel stepping increment and increased output to 64. The activation function used here was a Rectified Linear Unit activation function.

* Fourth Layer: Pooled over these 64 features using 2x2 pooling regions and a 2 pixel step

* Fifth Layer: In order to input these Convolved and Pooled features into a neural network one must flatten the output so that it can enter the fully connected layers

* Sixth Layer: 1000 nodes, RELU activation function n

* Seventh Layer: = 10 nodes, this was our output layer and used a softmax activation function to classify inputs into one of 10 possible digits.

Using this CNN neural network I was able to achieve (~99.3%) accuracy in classifying MNIST digits!!

Now I moved onto my selected Kaggle Competition (Flavours of Physics).