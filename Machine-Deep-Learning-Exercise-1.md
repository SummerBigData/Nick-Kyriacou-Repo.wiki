**Sparse Auto-Encoders**

All data, pictures, and scripts for this exercise can be found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Sparse_Auto_Encoder):

An auto encoder neural network is an unsupervised learning algorithm that applies back propagation. by setting the target values to be equal to the inputs y = x for each training sample. Typically there are very few units in the hidden layer. The job of the Auto-Encoder is to learn a hypothesis function h(x) = x so that its output closely matches the input of the function. Sparse Auto Encoders are used to discover interesting structure about the data. In this example we are given a set of 10 landscape images, and it is our job to correctly implement a sparse auto encoder to reconstruct input patches. The input patches are a set of 8x8 pixellated images that were randomly sampled from one of the 10 input images. 
The following is a picture of one of the input images: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Random_8x8_pixel.png)


When implementing gradient check to test my back propagation algorithm I achieve an extremely low value of ~1.057485e-05, thus I will proceed accordingly. 

**RESULTS**

An important feature to note is that all the data must be normalized to values between 0 and 1 because those are the ranges of values that the sigmoid produces. 

Borrowing excepts of Suren's Code I was able to produce the following images of the initial input units, activation units of the hidden layers, and output units. The purpose of this exercise is to create and show output images that are roughly equal to their inputs. Initially when implementing this section of the exercise I was achieving output images that all looked exactly the same and I was quite puzzled (and frustrated) by this! However I realized, that the sparsity parameter (Rho) was extremely sensitive and my initial value of 0.05 was far too high! Better results were achieved with a value of Rho = 0.01. To develop a reliable measurement of how closely my inputs matched my outputs, I used the same method as Suren and Matt by calculating the average deviation of each sample. This is expressed in the following equation. 

![](https://raw.githubusercontent.com/SummerBigData/SurenRepo/master/SparseAutoEnc/ErrEquationBetter.png)

The following are pictures of the input units, hidden layer activation units, and output units. Each picture will be accompanied by its associated average deviation from the input.
**Firstly are the pictures generated when Rho = 0.05**

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_0.0001_Beta_1.0_Rho_0.05_Input_Hidden_Output_Layers.png)
Avg. Error = 0.2987

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_0.01_Beta_1.0_Rho_0.05_Input_Hidden_Output_Layers.png) 
Avg. Error = 0.3172

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_1.0_Beta_1.0_Rho_0.05_Input_Hidden_Output_Layers.png)
Avg. Error = 0.3167

As one can see from these pictures all the output layers look exactly the same and there is a very very high average error (circa 30%)!!. Thus this was indicative that my sparsity parameter was too high and once lowering it I achieved much better results. Show below: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_0.0001_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.1079

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_0.001_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.2689 (odd that it is so high)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_0.01_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.1094

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_0.1_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = .1258

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_1.0_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.1560

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_10.0_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.2693

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_100.0_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.2645

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/Lambda_1000.0_Beta_1.0_Rho_0.01_Input_Hidden_Output_Layers.png)
Avg. Error = 0.2652

Here is a visualization of the input that would maximally activate one of the nodes in our hidden layer. This picture is for the parameters, Lambda = 1.0, Rho = 0.01, and Beta = 1
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Sparse_Auto_Encoder/Picture_Folder/activations_for_node_hidden_layerLamb_1_Beta_1.0_Rho_0.01.png)