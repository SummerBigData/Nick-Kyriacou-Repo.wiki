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