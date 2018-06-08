**Sparse Auto-Encoders**

An auto encoder neural network is an unsupervised learning algorithm that applies back propagation. by setting the target values to be equal to the inputs y = x for each training sample. Typically there are very few units in the hidden layer. The job of the Auto-Encoder is to learn a hypothesis function h(x) = x so that its output closely matches the input of the function. Sparse Auto Encoders are used to discover interesting structure about the data. In this example we are given a set of 10 landscape images, and it is our job to correctly implement a sparse auto encoder to reconstruct input patches. The input patches are a set of 8x8 pixellated images that were randomly sampled from one of the 10 input images. 
The following is a picture of one of the input images: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Random_8x8_pixel.png)