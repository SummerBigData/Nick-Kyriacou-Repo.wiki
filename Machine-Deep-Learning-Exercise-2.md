***Self-Taught Learning and Unsupervised Feature Learning***


**INTRODUCTION**
The purpose of this exercise is to build a classifier for handwritten digits using the sparse autoencoder and the softmax classifier. This exercise builds upon code previously written (see [Machine Deep Learning Exercise 1](https://github.com/SummerBigData/Nick-Kyriacou-Repo/wiki/Machine-Deep-Learning-Exercise-1)). First, my sparse autoencoder was trained on an unlabeled training set of handwritten digits. This was to produce penstroke-like features. Next these learned features were extracted from a labeled dataset of handwritten digits. These features were then used as inputs to the softmax classifier. 

In more concrete terms, for each training example in the labeled data-set. We forward propagated to obtain the activation of the hidden units a_2.  The ultimate goal is to distinguish between the digits from 0 to 4. Digits 5:9 were used as our unlabeled data-set to learn the features and obtain our W and B activation weights. Then a labeled data-set with the digits 0 to 4 was used to train the softmax classifier.  

The following are images of the hypothesis function, cost, and danfkadnfa


***RESULTS***

So far we have correctly optimized Weights W_1 and B_1 on the 5-9 digit training set. After Optimizing these weights the next step was to visualize the activation units of the hidden layer by plotting the inputs given by the following formula: 

![](https://github.com/SummerBigData/MattRepo/raw/master/StanfordSparseAutoencoder/images/maxactivationeqsmallerer.png)