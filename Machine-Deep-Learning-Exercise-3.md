**Linear Decoders With AutoEncoders**

**Exercise: Learning Color Features with Sparse Auto Encoders **

In this exercise I implemented a linear decoder which is a sparse autoencoder whose output layer uses a linear activation function. Then this linear decoder was applied to learn features, much like the previously built sparse autoencoder, but on color images from the STL-10 dataset. These features later were used in an exercise for convolution and pooling for classify STL-10 images. All scripts, plots, and data files for this exercise can be found [here:](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Linear_Decoders_With_Auto_Encoders)

The difference between working with greyscale images and translating to colored images is that now there are three times as many features, each corresponding to either a Red,Green, or Blue pixel (RGB). However in terms of the sparse autoencoder this presents little challenge as one can just ravel all of these three pixels into a long vector (the vector will have 3 times the number of features as the greyscale image). 

The sparse autoencoder learned features on 100,000 small 8x8 patches that were sampled from the larger 96x96 STL-10 images. The parameters of the autoencoder were as follows. There were 192 features learned for each input (this corresponds to 8x8 patch x 3 (RGB pixels). The size of the hidden layer was 400 units. Once the cost function was minimized by first ensuring that the cost and back propagation functions were working correctly we plotted the inputs that maximally activated the hidden unit. The following is the Visualization of the features which look like edges and color gradients.

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Linear_Decoders_With_Auto_Encoders/Picture_folder/activations_for_node_hidden_layer_Lamb_0.003_Beta_5.0_Rho_0.035.png)

The parameters used for this were Lambda = 0.003, Beta = 5.0 and Rho = 0.035. This matches the parameters given to us in the instructions