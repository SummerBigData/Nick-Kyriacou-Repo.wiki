After receiving relatively poor results consistently using multiple NN with various configurations, I decided to play around a bit with the given training data for fun. My first idea was the check the effect of my pre-processing (to see whether or not I was effectively normalizing my data). Thus I created histograms of each feature both before and after my pre-processing( Before Plots [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Flavours_of_Physics/Picture_Folder/Before): ) && (After Plots [here](https://github.com/SummerBigData/Nick-Kyriacou-Repo/tree/master/Flavours_of_Physics/Picture_Folder/After):). Here are a few examples to see my pre-processing. 

For my pre-processing of the data we used the MinMaxScaler function from the sklearn library.

Before:
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Before/before_pre_processingp1_IP.png)

After:
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/After/after_pre_processingp1_IP.png)

Before:
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Before/before_pre_processingFlightDistance.png)

After: 
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/After/after_pre_processingFlightDistance.png)

Before:
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Before/before_pre_processingVertexChi2.png)

After:
![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/After/after_pre_processingVertexChi2.png)

Next I decided to make a correlation matrix to see how well each feature was correlation to the other, for a NN if many features are strongly correlated this can cause the Network to perform poorly.

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Feature_Correlation_Plot.png) 

I apologize for the small picture but one can always zoom in. One important thing to note is that it seems most of the features are uncorrelated with each other. (Exception is that I do not know the correlations for the four variables: mass, production, min_ANNmuon, & signal because since I don't have these features in the test set I shouldn't train on them in the training set). If there are many uncorrelated features this is good news because it means that training any kind of classifier (especially NN's) won't suffer from multi-collinearity. Multi-collinearity is bad because it creates redundant information and can skew a model.

I have now added in the correlation matrix for all 51 variables. Darker shades of red indicate high positive correlations while high negative correlations are given by darker shades of blue. 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Feature_Importance_All.png)

Now using Tableau: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Signal_Mass.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Signal_Mass_Lifted.png)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Mass_Production_Signal_Colors.png)

Finally we have our best plot which shows mass as a "Golden Feature". This feature alone can almost perfectly simulate between background and signal events.

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Mass_as_Golden_Feature.png)