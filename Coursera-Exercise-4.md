**Multi-Class Classification and Neural Networks**

In this exercise I implemented one-vs-all logistic regression and neural networks to recognize hand-written digits. I used regularized logistic regression and neural networks to recognize handwritten digits (from 0 to 9).
 
The codes and plots made for this exercise can be found here: 

Initially I had to write several function, including a function that calculated the sigmoid given theta and the inputs, a function that calculated the regularized cost function and one that calculated the gradient of the regularized cost function. 

These functions were as follows:

![](http://deeplearning.stanford.edu/wiki/images/math/b/b/3/bb3791d463b832a88731b94f1d8e5279.png)

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex5/img33.png)

![](http://deeplearning.stanford.edu/wiki/images/math/b/9/e/b9e08cd04d5328fec470b92aa27dc8cc.png)


The following is the picture outputted from a function i wrote that creates a list of binary digits from the training examples:

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_4_Coursera/List_of_Handwritten_Digits.png)