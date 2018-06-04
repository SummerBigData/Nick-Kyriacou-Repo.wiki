**Multi-Class Classification and Neural Networks**

In this exercise I implemented one-vs-all logistic regression and neural networks to recognize hand-written digits. I used regularized logistic regression and neural networks to recognize handwritten digits (from 0 to 9).
 
The codes and plots made for this exercise can be found here: 
https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Exercise_4_Coursera

Initially I had to write several function, including a function that calculated the sigmoid given theta and the inputs, a function that calculated the regularized cost function and one that calculated the gradient of the regularized cost function. 

These functions were as follows:

![](http://deeplearning.stanford.edu/wiki/images/math/b/b/3/bb3791d463b832a88731b94f1d8e5279.png)

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex5/img33.png)

![](http://deeplearning.stanford.edu/wiki/images/math/b/9/e/b9e08cd04d5328fec470b92aa27dc8cc.png)


The following is the picture outputted from a function i wrote that creates a list of binary digits from the training examples:
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/List_of_Handwritten_Digits.png)

Now here is a histogram of all the percentages that numbers were correctly identified with differing values of lambda using regularized logistic regression:


![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/image.png)


Note that as expected for smaller lambdas the percentages correctly guessed becomes increasingly better (closer and closer to 100%) which is to be expected because this represents an attempt to over fit the model. Also note that the legend entries for lambda = 0.1 and .01 are switched such that the orange bar corresponds to lambda = 0.1 and the grey bar for lambda = 0.01.

The next step in this exercise was to implement Neural Networks with an input layer, a hidden layer, and an output layer, using a set of weights given to us by Coursera. The following is the output of the percentages each number was guessed correctly using their sets of weights. All values are higher than 95% with 9 being the digit most easily identified.


 0 = [98.2]

 1 = [97. ]

 2 = [96. ]

 3 = [96.8]

 4 = [98.4]

 5 = [98.6]

 6 = [97. ]

 7 = [98.2]

 8 = [95.8]

 9 = [99.2]


Finally, just for fun, I took 10 instances of the digitization of each unit of the hidden layer (10 units total). It is really cool to note the striking similarities between the different instances of each unit of the hidden layer.


![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_0_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_1_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_2_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_3_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_4_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_5_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_6_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_7_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_8_Hidden_Layer.png)
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/Digit_9_Hidden_Layer.png)