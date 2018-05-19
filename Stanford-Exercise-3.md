After successfully completing Exercise 2 and gaining introduction into Linear Regression, the cost function and gradient descent, the next step was to do a problem involving Multivariate Linear Regression. In addition to investigating Multivariate Linear regression, the relationship between the cost function, the convergence of gradient descent, and the learning rate (alpha) was also examined. 47 data points (houses) were used in total, each one consisting of a pair of inputs (x) for the living area and the number of bedrooms of each house and the outputs (y) containing the price for each house.
After adding the intercept (x-int = 1) to the input matrix, the next step was to re-scale both the inputs by subtracting - mean and dividing by the standard deviation. This was done because living areas (in square feet) as about 1000 times the number of bedrooms. This large discrepancy would make a huge difference in the efficiency of the gradient descent algorithm.
As in Exercise 2, the gradient descent method was repeated (Shown again in its generalized form):

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex3/img7.png)

and ![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex3/img8.png)

However in this instance, instead of performing individual vector component calculations and summing over them, I decided to perform matrix operations to give a more succinct answer. 


Now let's move on to the examination of relationship between the Cost function (J(Θ)), alpha and the convergence. An initial value of alpha was chosen of .7 and the gradient descent method was run for 50 iterations, for each iteration J(Θ) was calculated and stored in a vector J. Then the values of J were plotted against the number of the iteration. The following are several plots of J against the number of iterations for various alpha values to help determine the most effective learning rate (alpha).



