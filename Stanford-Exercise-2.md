This first exercise that we did provided an introduction to linear regression and to the method of gradient descent. Initially we were given some data for ages of boys between 2-8 years old and their respective heights (in meters). There were 50 total sets of data points. Here is a scatter plot of the data:





Using the Linear regression model of

   ![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex2/img6.png)

And the batch gradient descent update rule (with an alpha of 0.07): 

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex2/img7.png)

The Theta vector was initialized to 0 and after one iteration the theta_0 and theta_1 values were recorded as follows: 

 Theta_0 = 0.074528023822

 Theta_1 = 0.380021672508

The following is a scatter plot with a superimposed line of best fit using the theta_0 and theta_1 values of 0.0745 and 0.3800 respectively.

Next the gradient descent process was repeated 1500 times until convergence and the following theta_0 and theta_1 were achieved: 

 Theta_0 = 0.75011319593 

Theta_1 = 0.0638901376215

Here is a scatter plot of the data with the linear regression line superimposed with the final theta_0 and theta_1 values of 0.7502 and 0.0639 respectively. 



Finally the cost function (J(Θ)) was plotted as a 3D surface plot. This helps up to better visualize the relationship between the parameters Θ(0) and Θ(1). To provide a check of our work we can see that there is a minimum around the region of theta_0 = 0.7502 and theta_1 = 0.0639. 