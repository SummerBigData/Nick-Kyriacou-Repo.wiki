**Convolution & Pooling**

In this exercise I will use the features previously learned on randomly sampled 8x8 patches from images on the STL-10 dataset to classify images from a slightly reduced STL-10 dataset by applying convolution and pooling. This reduced dataset contains images from 4 classes (airplanes, cars, cats, and dogs). All plots,data, and scripts used for this exercise can be found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Convolution_AND_Pooling):

The First step of this exercise was to load up the training and test images and labels. To get a feel for what sort of images we are classifying let us take a look. 

The following is a grid of 30 randomly sampled Training Images:

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Convolution_AND_Pooling/Picture_folder/30_Sample_Training_Images.png)

Next is a grid of 30 randomly sampled Test Images: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Convolution_AND_Pooling/Picture_folder/30_Sample_Test_Images.png)

Next I am working to implement my convolution.