##  **Convolution & Pooling**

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

This exercise was very similar in scope to the previous problem of classifying the images of planes, cars, dogs, and cats. Instead however, we will be classifying the 60,000 sets of handwritten digits provided by the MNIST dataset. The following is a condensed breakdown of the process:

* First I extracted 10,0000 random 15x15 patches of images from the MNIST dataset. Code found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/MNIST_Convolution_AND_Pooling/Extracting_samples.py):

* Next I ran this set of 10k 15x15 images through a sparse autoencoder, and varied the parameters until I achieved suitable visualization of my output layer. One example of good parameters I found were to have a hidden layer of 100 nodes. Lambda = 10, Beta = 0.3, and Rho = 0.05. Code found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/MNIST_Convolution_AND_Pooling/Sparse_Auto_Encoder.py): 

* Thirdly, I took these features found in my sparse auto encoder and ran these features through my CNN_Exercise.py code. In that script I convolved and pooled those features from my sparse autoencoder for both my Test and Training MNIST dataset. These two sets of convolved and pooled features were written to an output file (.out). Code found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/MNIST_Convolution_AND_Pooling/CNN_Exercise.py): 

* After this I ran my Convolved and Pooled features for the Training MNIST dataset through a softmax classifier. Some refinement of parameters was necessary here, but it was found that a lambda parameter on the order of magnitude 1e-4 gives extremely good percentages. Note that I changed the hidden layer size to 36. Code found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/MNIST_Convolution_AND_Pooling/Soft_Max.py):

* Once the best set of theta values were calculated that optimized the softmax classifer, these optimal thetas values were taken and "fed-forward" once with the Convolved and Pooled MNIST Test set features. From the output layer that was returned it was straightforward to calculated the percentages that each digit was correctly guessed. This step was done together with the softmax classifier. Code found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/MNIST_Convolution_AND_Pooling/Soft_Max.py):

Here is the sample output for the softmax classifier with a hidden layer of 36 nodes and a lambda of 1e-4: 

99.6938775510204

99.73568281938327

98.06201550387597

98.41584158415841

98.26883910386965

98.20627802690582

97.80793319415449

96.98443579766537

97.94661190965093

96.63032705649157

