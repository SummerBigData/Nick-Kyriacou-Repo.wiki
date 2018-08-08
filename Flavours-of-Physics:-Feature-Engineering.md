To improve my submission score I decided to create some "_new_" features that my model would be free to classify on. This was quite fun to do because while I am not entirely sure of the physical meaning and use of many of these features I got to spend a ton of time exploring and playing around with various parameters. Because I had previously run into issues with passing the correlation test (Receiving a KS score >0.09) in several submissions, I preferred to avoid this issue entirely and just focus on implementing features for a base ML-model that I knew would pass the KS test. Thus I went back to my XGB and RF model and used the following parameters: I had 300 trees in my Random Forest Classifier and 350 trees in my XGB (with a max depth of 6). Interestingly enough for a few submissions using higher numbers of tree sizes (about 450+) I ran into submission errors where I would calculate probabilities > 1 (very odd!!!).

To check my additional features against something I did a baseline run with no added features. This submission received a score of 0.98225. Then after much exploration I discovered three features that most improved my submission score. The features I constructed were:  "Flight_Distance_Significance", "Isolation_Min", "Isolation_Max", "DOCA_Min", & "DOCA_Max".

 "Flight_Distance_Significance" was calculated for each event by taking my "Flight_Distance" feature and dividing by the associated "Flight_Distance_Error".

"DOCA_Min" (and Max) were found for each event respectively by locating the values of the three features "DOCA_one", "DOCA_two", "DOCA_three" and then just taking the lowest (or highest) value of those three features.

"Isolation_Min" (and Max) was found in the same fashion as DOCA_Min (and Max) by taking the smallest (or largest) value of the following variables for each event "Isolationa", "Isolationb", "Isolationc", "Isolationd", "Isolatione", "Isolationf"

Some of the motivation for finding the minimum/maximum value across several similar features is that for the features chosen, they all A) seemed to be used quite sparingly in my XGB model (check feature importance plot) and B) they were relatively highly correlated with signal. Thus in combining several features down to a single value I hoped to increase my ROC score by allowing it more meaningful parameters and to hopefully decrease my KS score as well by limiting over-classification based strictly on signal. 

Now that we have discussed how these features were created we can quickly explain results. 

![](https://github.com/SummerBigData/Nick-Kyriacou-Repo/blob/master/Flavours_of_Physics/Picture_Folder/Feature_Engineering_Part1.png)

In conclusion the following features chosen in tandem most greatly increased my ROC score (Flight_Dist_Sig, Isolation_Min, and DOCA_Max) used together achieved a submission score of 0.982516 which is 0.000266 higher than my best submission score so far! This places me at 507/674. I am going to continue experimenting with various other features.