After successfully completing Exercise 2 and gaining introduction into Linear Regression, the cost function and gradient descent, the next step was to do a problem involving Multivariate Linear Regression. In addition to investigating Multivariate Linear regression, the relationship between the cost function, the convergence of gradient descent, and the learning rate (alpha) was also examined. 47 data points (houses) were used in total, each one consisting of a pair of inputs (x) for the living area and the number of bedrooms of each house and the outputs (y) containing the price for each house. The code and all assorted pictures for this Exercise can be found here: 
https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Exercise_2


After adding the intercept (x-int = 1) to the input matrix, the next step was to re-scale both the inputs by subtracting - mean and dividing by the standard deviation. This was done because living areas (in square feet) as about 1000 times the number of bedrooms. This large discrepancy would make a huge difference in the efficiency of the gradient descent algorithm.


As in Exercise 2, the gradient descent method was repeated (Shown again in its generalized form):

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex3/img7.png)

and ![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex3/img8.png)

For 100 iterations at an alpha value of 1 the following Theta values were calculated:

Theta(0) = 340412
Theta(1) = 109447
Theta(2) = -6578.35

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/Bedrooms_Price.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/House_Area_vs_Price.png)

These match the correct (given) answers quite well which is a good indication of the success of our gradient descent.
Next when applying the Normal Solutions method we achieve starkly different Theta values. This is because the features don't need to be scaled when using the normal solutions method.

Theta(0) = 89597.9095
Theta(1) = 139.21067
Theta(2) = -8738.01911

In each case of Theta values given (using scaled and un-scaled input features respectively) the prediction for a house price with 3 bedrooms and 1650 square feet is given as $293081.45767 as is predicted.

Now let's move on to the examination of relationship between the Cost function (J(Θ)), alpha and the convergence. An initial value of alpha was chosen of .7 and the gradient descent method was run for 50 iterations, for each iteration J(Θ) was calculated and stored in a vector J. Then the values of J were plotted against the number of the iteration. The following are several plots of J against the number of iterations for various alpha values to help determine the most effective learning rate (alpha).

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/alpha_10.0.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/alpha_1.0.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/alpha_.50.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/alpha_.10.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_2/alpha_0.01.png)

