**Neural Networks Continued**

In this weeks exercise I learned how to train Neural Networks. I gained experience implementing the back propagation algorithm to train my Neural Network to minimize the cost function. All the code and plots for this Exercise can be found [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/machine_learning_ex4).

**IMPLIMENTATION**
A Neural Network of 3 layers was created. The first layer was the input layer. The Second was the hidden layer which contained 26 different units (including a bias element). The final layer was the output layer, this layer contained 10 elements. One element for each possible digit classification. The data utilized for this exercise was the same data as that of Coursera Exercise 3, and a set of weights (Theta1 and Theta2) were given to be used for each layer. Firstly the hypothesis (sigmoid) function for logistic regression was utilized. As a reminder these functions were utilized

Hypothesis: ![](http://deeplearning.stanford.edu/wiki/images/math/b/b/3/bb3791d463b832a88731b94f1d8e5279.png)

Regularized Cost Function: ![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex5/img33.png)

Finally the BackPropagation algorithm was implemented in order to calculate the gradient of the cost function that was to be used in Minimizing the cost function. For those unfamiliar with Backpropagation the following [WIKIPEDIA](https://en.wikipedia.org/wiki/Backpropagation) page gives an excellent discussion of the algorithm. 


**BACKPROPOGATION**

**RESULTS**
After correctly setting up and implementing the Backpropagation algorithm. The Scipy.optimize.minimize function was utilized to generate the Theta values (parameters to fit our hypothesis) such that the cost function would be lowered to its smallest possible value. This was done two times. Once using the initial set of weights given to us and the second time by using a randomly generated set of weights. The value of the cost function was printed out as follows:
The associated percentages each digit was guessed correctly were:

('Lowest cost function ', '1.087816481757174')

Percentages each number was guessed correctly using a neural network

[[95.6]

 [97.4]

 [82.6]

 [85.4]

 [85.8]

 [64.6]

 [93.6]

 [88.6]

 [85. ]

 [80. ]]

After it was deemed the program was working correctly the next step was to move onto the MNIST Dataset

**MNIST DATASET**
For the MNIST Data-set we are given 60,000 training examples and 10,000 test examples. Each example is a 28x28 pixel instead of the 20x20 pixel previously used so we must reshape the number of features and units in our hidden layer for this exercise. The input (x) array was reshaped to be a (60000,784) and the size of the hidden layer is now a 36 units long array, as opposed to the previous 25, (26 with the bias element added in).
So far my backpropagation and cost function have been successfully converted to the MNIST dataset and I am able to read in the files. Additionally I have set some very long runs that will create bar charts of how well the training data performs when using certain lambda values ranging from 1000 to .01. A different bar chart will be created for a training set size of 10000,20000,30000,40000,50000, and 60000 data entries. Because I am optimizing the cost function several times (once per value of lambda) and there are a large number of training runs the code will take some time to process and is currently running on OSC. 
UPDATE: The code has finished running and here are the plots. They will be posted in ascending order according to training size. (From 10,000 samples to 60,000 samples)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/machine_learning_ex4/Different_Lambdas_10000_training_size_25_length_hidden.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/machine_learning_ex4/Different_Lambdas_20000_training_size_25_length_hidden.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/machine_learning_ex4/Different_Lambdas_30000_training_size_25_length_hidden.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/machine_learning_ex4/Different_Lambdas_40000_training_size_25_length_hidden.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/machine_learning_ex4/Different_Lambdas_50000_training_size_25_length_hidden.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/machine_learning_ex4/Different_Lambdas_60000_training_size_25_length_hidden.png)

Initially the high lambda values (1000,100) perform quite poorly and are indicative of underfitting on the model, however as expected when we increase the training sample size we can combat this underfitting and the performance increases. 