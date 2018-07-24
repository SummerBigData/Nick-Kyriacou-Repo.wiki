### **Flavours of Physics: Finding τ → μμμ**



**INTRODUCTION**

This competition deals with physics created at the Large Hadron Collider (LHC). The focal point of the challenge is to develop some machine learning software that will attempt to decipher whether or not a Tau to 3 muons (τ- → μ-μ+μ-) appeared in an event at the LHC. The catch is that this (τ → μμμ) decay does not actually exist in nature (or at least we have never seen it). This proposed decay violates lepton flavour, which is not a fundamental conservation as predicted in the STM, however for unknown reasons this conservation holds true to this day. Should such a decay be discovered, this would be a clear indication of "long-sought, new physics".


We were given a combination of both real data from the LHCb experiment at the LHC and simulated data of the τ → μμμ decay. The simulated data is necessary, because as I repeat such decays are not found in nature yet and no real data of a decay exists. We are given a list of features describing each event. Such features can be found on this [page](https://www.kaggle.com/c/flavours-of-physics/data). One important detail to note is that there are several features given to us in the training set, but not provided in the testing set. Thus I removed those features from my training set as well. These features were: (mass,production, min_ANNmuon, and signal (testing labels).

In addition to determining whether a specific event was a background or signal there were 2 seperate tests that our model had to pass before it could run on the testing set. These were the [Agreement](https://www.kaggle.com/c/flavours-of-physics#agreement-test) and [Correlation](https://www.kaggle.com/c/flavours-of-physics#correlation-test) tests. The links will give more detail about each test. Scoring for this competition was based on calculating the weighted area under the ROC curve. I am not sure what this means at the moment but will update once I understand more.

Note: For now I have yet to figure out how to make submissions on kaggle, so I will evaluate my model based on a seperate validation set that seperates a portion of the training data. For now I will have 80% of my data as training and evaluate my model on the 20% validation set. 

