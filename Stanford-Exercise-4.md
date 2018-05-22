**Logistic Regression and Newton's Method**

In this exercise we were given a set of data with 80 training sets that consisted of the set of student's scores on two standardized exams and whether or not the student was admitted into a college. Several of the objectives were to: 
* Take the provided data and calculate the line that best separates the data 
* Plot the line on the data
* Plot the cost function vs. number of iterations. 
* Calculate the best theta values 
* Calculate what percent chance a student who scores x1 = 20, x2 = 80 has on passing the final

All the code written and pictures used for this exercise can be found here:

https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Exercise_3

The following is a scatter plot of the Exam 1 and 2 scores of students who were either accepted or rejected into a college.

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_3/Initial_Data_Plot.png)

Next, logistic regression was implemented using the following hypothesis, cost, update rule, gradient, and Hessian functions respectively: 

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex4/img5.png)

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex4/img8.png)

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex4/img9.png)

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex4/img10.png)

![](http://openclassroom.stanford.edu/MainFolder/courses/MachineLearning/exercises/ex4/img11.png)

Using Newton's Method it was determined that the final values of theta achieved (after about 20 iterations) were:

Theta_0 = -16.379

Theta_1 = 0.1483
 
Theta_2 = 0.1589

Note that the Theta values changed very little after about 4 iterations and they match the answer key as expected.
Next is a plot of the Cost function (J(Θ)) against the Iteration Number. Notice how it drops suddenly (almost converges after 1 iteration) and approximately converges to its minimum after about 5 repetitions.

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_3/Cost_Function.png)

Next the decision boundary line was plotted:

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Exercise_3/Decision_Boundary_LIne.png)

Finally the Probability that a student with a first exam score of 20 and a second exam score of 80 was NOT admitted to the college was calculated to be: 66.8%