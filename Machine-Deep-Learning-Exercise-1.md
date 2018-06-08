**Sparse Auto-Encoders**

An auto encoder neural network is an unsupervised learning algorithm that applies back propagation. by setting the target values to be equal to the inputs y = x for each training sample. Typically there are very few units in the hidden layer. The job of the Auto-Encoder is to learn a hypothesis function h(x) = x so that its output closely matches the input of the function. Sparse Auto Encoders are used to discover interesting structure about the data. In this example we are given a set of 10 landscape images, and it is our job to correctly implement a sparse auto encoder to reconstruct input patches. The input patches are a set of 8x8 pixellated images that were randomly sampled from one of the 10 input images. 
The following is a picture of one of the input images: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Random_8x8_pixel.png)

So far I have implemented my Sparsity Cost function and Back-propagation and am currently working through some bugs. The next steps once I fix these bugs is to check that my gradient outputted is quite low. And also to normalize my data between 0 and 1, because some of the input pixels have values from -1 to 1. Afterwards I should be able to provide pictures of the input and output images of the Sparse Auto-encoder to show that they are roughly equal. 