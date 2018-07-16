***Self-Taught Learning and Unsupervised Feature Learning***

All the code, data, and pictures used for this exercise can be found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Self_Taught_Learning): 

**INTRODUCTION**

The purpose of this exercise is to build a classifier for handwritten digits using the sparse autoencoder and the softmax classifier. This exercise builds upon code previously written (see [Machine Deep Learning Exercise 1](https://github.com/SummerBigData/Nick-Kyriacou-Repo/wiki/Machine-Deep-Learning-Exercise-1)). First, my sparse autoencoder was trained on an unlabeled training set of handwritten digits. This was to produce penstroke-like features. Next these learned features were extracted from a labeled dataset of handwritten digits. These features were then used as inputs to the softmax classifier. 

In more concrete terms, for each training example in the labeled data-set. We forward propagated to obtain the activation of the hidden units a_2.  The ultimate goal is to distinguish between the digits from 0 to 4. Digits 5:9 were used as our unlabeled data-set to learn the features and obtain our W and B activation weights. Then a labeled data-set with the digits 0 to 4 was used to train the softmax classifier.  

The following are images of the hypothesis function, regularized cost, and gradient of the cost function
The hypothesis function for the softmax regression is: 

![](https://camo.githubusercontent.com/130284e56266216e509cf5a6ff129c912fbdb338/687474703a2f2f646565706c6561726e696e672e7374616e666f72642e6564752f77696b692f696d616765732f6d6174682f612f632f302f61633031646563343361663130313364386234663832323862633130636534322e706e67)

It's associated Regularized Cost and Gradient Functions are as follows: 

![](https://camo.githubusercontent.com/cd38a6c5dd375e36ff087dcb00a9641c1243a9f8/687474703a2f2f646565706c6561726e696e672e7374616e666f72642e6564752f77696b692f696d616765732f6d6174682f342f372f312f34373135393264383263376635313532366262333837366336623066383638642e706e67)

![](https://camo.githubusercontent.com/547003182d74ce85764c146ffb2f7c9bc03d983a/687474703a2f2f646565706c6561726e696e672e7374616e666f72642e6564752f77696b692f696d616765732f6d6174682f332f612f662f33616662346239313831613330363364646336333930393962633931393139372e706e67)

***RESULTS***

So far we have correctly optimized Weights W_1 and B_1 on the 5-9 digit training set. After Optimizing these weights the next step was to visualize the activation units of the hidden layer by plotting the inputs given by the following formula: 

![](https://github.com/SummerBigData/MattRepo/raw/master/StanfordSparseAutoencoder/images/maxactivationeqsmallerer.png)

Theoretically we should see pen-strokes in our image template. However, varying the parameters Beta, Lambda, and Rho will all provide different images. Thus a series of tests had to be done to determine the best possible Beta, Lambda, and Rho parameters. The first step was to determine the proper Rho.  The following are pictures for several different values of Rho. 
For a Rho = 0.1 ![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_55_Beta_3_Rho_0.1.png)

For a Rho = 0.05 
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_1_Beta_1.0_Rho_0.05.png)

For Rho = 0.01 ![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_10_Beta_0.01_Rho_0.01.png)

As we can see the Rho of (0.05) gives us much better results than anything higher or lower. The next step was to fix this Rho value and change for different lambda values to see which value gave us the best visualization image.


Thus alternating different lambda values while keeping Rho and Beta fixed we created the following image: (If difficult to read then look at each individual picture.
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Beta_1.0_Rho_0.05.jpg)

From here it was determined that a lambda of 100 obtained the best weights. Afterwards the next step that I am currently doing is to implement the softmax regression and train the W_2 and B_2 weights on 0-4 MNIST digits. Then to see if we can correctly guess the images. 

Currently we are looking at processing images for Rho = 0.05, Lambda = 1.0 or Lambda = 100.0 and changing Beta

First: Lambda = 100.0 & Rho = 0.05

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_100_Beta_0.01_Rho_0.05.png)
Beta = 0.01

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_100_Beta_0.1_Rho_0.05.png)
Beta = 0.1

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_100_Beta_10_Rho_0.05.png)
Beta = 10

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_100_Beta_100_Rho_0.05.png)
Beta = 100

Second)  Lambda = 1.0 & Rho = 0.05

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_1_Beta_0.01_Rho_0.05.png)
Beta = 0.01

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_1_Beta_0.1_Rho_0.05.png)
Beta = 0.1

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activation_Units_Lambda_1_Beta_10_Rho_0.05.png)
Beta = 10




############################## UPDATED WIKI SECTION #######################################
After making some small updates to my cost function for my sparse auto encoder, I have received even better visualizations of the keystrokes which I will show here. All of these visualizations use Rho = 0.1

For Lambda = 0.003, Beta = 3

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activations_for_hidden_layer_node_Lamb_0.003_Beta_3_Rho_0.1.png)

For Lambda = 0.03, Beta = 3

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activations_for_hidden_layer_node_Lamb_0.03_Beta_3_Rho_0.1.png)
For Lambda = 0.3, Beta = 3

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activations_for_hidden_layer_node_Lamb_0.3_Beta_3_Rho_0.1.png)

For Lambda = 3e-5, Beta = 3

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activations_for_hidden_layer_node_Lamb_3e-05_Beta_3_Rho_0.1.png)

For Lambda = 3e-6, Beta = 3

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activations_for_hidden_layer_node_Lamb_3e-06_Beta_3_Rho_0.1.png)

For Lambda = 3e-7, Beta = 3

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Self_Taught_Learning/Picture_Folder/Visualizing_Activations_for_hidden_layer_node_Lamb_3e-07_Beta_3_Rho_0.1.png)

Next when I attempt to classify the MNIST dataset by optimizing the hidden layer  -> output layer weights with a soft-max classifier I achieve excellent percentages using some of the finer tuned parameters. Here is a sample of the output percentages for the following parameters: 

('Lambda = ', 3e-06)
('Beta = ', 3)
('Rho = ', 0.1)
Percentages each number was guessed correctly using a neural network. Soft Max was tested on the 0-4 MNIST dataset images. 

0 = [96.74151612]

1 = [97.13734797]

2 = [89.19100369]

3 = [91.40433861]

4 = [96.02875727]


