## **Correlation Test**

While the first edition of Exploration of Data was focused on looking at correlation between individual features and understanding the Mass agreement test. In particular, how mass was so highly correlated with signal (a "Golden Variable"). This wiki entry will look into what is preventing me from passing the correlation test, whether or not my classifier was differentiating too strongly based on simulated vs real LHCb data. Particularly interesting is that because any simulation is not perfect there are particular artifacts within the dataset that allow machine algorithms to easily "catch on" to whether certain decays are signal or background. Thus I will investigate primarily how strongly certain variables are correlated with signal and examine if that is a result of poor simulation. 

Here is a plot of the 15 features most highly correlation with Signal:

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Highest_Signal_Correlations.png)

Note that because production is ~100% correlation with signal, I decided to also see what features were highly correlated with production: 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Highest_Production_Correlations.png)

Let us also reference our feature importance plot made using xgboost classifier to see if we can find any similarities. 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/XGB_Feature_Importance.png)

Now here are some histograms (with distinctions between the background and signal events) of several features that rank highly in my correlation with signal and production plots.


![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/IPSignificance_Signal_Background.png)

**Impact Parameter Significance** (whatever that means...)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/IP_Signal_Background.png)

**Impact Parameter**

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/ISO_SumBDT_Signal_Background.png)

**ISO_SumBDT **

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Iso_SIgnal_Background.png)

**Iso ** (Isolation Track Variable)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Isolatione_Signal_Background.png)

**Isolatione ** (Isolation Track Variable)

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/VertexX2_signal_background.png)

**Vertex X^2**

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/p0_track_Chi2_Dof.png)

**particle_0 track X^2 Dof**