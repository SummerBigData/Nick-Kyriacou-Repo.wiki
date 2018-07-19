## ### **Convolution & Pooling**

In this exercise I will use the features previously learned on randomly sampled 8x8 patches from images on the STL-10 dataset to classify images from a slightly reduced STL-10 dataset by applying convolution and pooling. The exercise itself can be found [here](http://deeplearning.stanford.edu/wiki/index.php/Exercise:Convolution_and_Pooling):
This reduced dataset contains images from 4 classes (airplanes, cars, cats, and dogs). All plots,data, and scripts used for this exercise can be found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Convolution_AND_Pooling):

The First step of this exercise was to load up the training and test images and labels. To get a feel for what sort of images we are classifying let us take a look. 

The following is a grid of 30 randomly sampled Training Images:

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Convolution_AND_Pooling/Picture_folder/30_Sample_Training_Images.png)

Next is a grid of 30 randomly sampled Test Images: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Convolution_AND_Pooling/Picture_folder/30_Sample_Test_Images.png)

As a reminder from our previous exercise this is a picture of the learned features from the self-taught-autoencoder that was repeated for this exercise: ![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Linear_Decoders_With_Auto_Encoders/Picture_folder/activations_for_node_hidden_layer_Lamb_0.003_Beta_5.0_Rho_0.035.png?raw=true)
Update: I have successfully implemented both my convolution and Pooling. The next step after this is to run these convolved and pooled images through a soft-max classifier to optimize the theta weights in order to classify images with a high degree of accuracy. This was also implemented successfully and the theta weights were optimized. When testing our data by feeding forward on the test set with the theta weights the following percentages were obtained:

Class 0  = 89.125 (Planes)

Class 1 = 86.5  (Cars)

Class 2 = 75.125 (Cats)

Class 3 - 70.125 (Dogs)

The next step is an extension of this exercise in which I will attempt to use a combination of Convolution and Pooling and Neural Networks to better classify the MNIST data-set. For this data-set I have successfully convolved and Pooled and am currently working on running data through the softmax classifier and calculating the percentages.


## **Convolution Neural Networks PART 2: MNIST Digit Recognition**