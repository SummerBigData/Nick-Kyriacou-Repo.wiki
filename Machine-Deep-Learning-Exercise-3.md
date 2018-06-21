**Linear Decoders With AutoEncoders**

**Exercise: Learning Color Features with Sparse Auto Encoders **

In this exercise I implemented a linear decoder which is a sparse autoencoder whose output layer uses a linear activation function. Then this linear decoder was applied to learn features, much like the previously built sparse autoencoder, but on color images from the STL-10 dataset. These features later were used in an exercise for convolution and pooling for classify STL-10 images. All scripts, plots, and data files for this exercise can be found here: FIX ME

The difference between working with greyscale images and translating to colored images is that now there are three times as many features, each corresponding to either a Red,Green, or Blue pixel (RGB). However in terms of the sparse autoencoder this presents little challenge as one can just ravel all of these three pixels into a long vector (the vector will have 3 times the number of features as the greyscale image). 
