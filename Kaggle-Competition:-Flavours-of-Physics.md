### **Flavours of Physics: Finding τ → μμμ**



**INTRODUCTION**

This competition deals with physics created at the Large Hadron Collider (LHC). The focal point of the challenge is to develop some machine learning software that will attempt to decipher whether or not a Tau to 3 muons (τ- → μ-μ+μ-) appeared in an event at the LHC. The catch is that this (τ → μμμ) decay does not actually exist in nature (or at least we have never seen it). This proposed decay violates lepton flavour, which is not a fundamental conservation as predicted in the STM, however for unknown reasons this conservation holds true to this day. Should such a decay be discovered, this would be a clear indication of "long-sought, new physics".


We were given a combination of both real data from the LHCb experiment at the LHC and simulated data of the τ → μμμ decay. The simulated data is necessary, because as I repeat such decays are not found in nature yet and no real data of a decay exists. We are given a list of features describing each event. Such features can be found on this [page](https://www.kaggle.com/c/flavours-of-physics/data). One important detail to note is that there are several features given to us in the training set, but not provided in the testing set. Thus I removed those features from my training set as well. These features were: (mass,production, min_ANNmuon, and signal (testing labels).

In addition to determining whether a specific event was a background or signal there were 2 seperate tests that our model had to pass before it could run on the testing set. These were the [Agreement](https://www.kaggle.com/c/flavours-of-physics#agreement-test) and [Correlation](https://www.kaggle.com/c/flavours-of-physics#correlation-test) tests. The links will give more detail about each test. Scoring for this competition was based on calculating the weighted area under the ROC curve. I am not sure what this means at the moment but will update once I understand more.

Note: For now I have yet to figure out how to make submissions on kaggle, so I will evaluate my model based on a seperate validation set that seperates a portion of the training data. For now I will have 80% of my data as training and evaluate my model on the 20% validation set. 

## Simple_NN.py 

This script simply reads in the data and attempts to use a simple neural network for classification. To make computations easier we will initially only use a fraction of the dataset (20,000 entries). Additionally I used 20% of the training set for validating the cost function. The script can be found here: 

* First Layer: input nodes = 46 (one for each feature), activation function = sigmoid.

* Second Layer: nodes = 1000, activation function = sigmoid.

* Third Layer: output nodes = 2 (we classify as either background or signal). Activation function = softmax.

Using this simple 3 layer neural network I achieved accuracies of ~(61%) on the validation set. Obviously this is not an ideal result, but achieving >50% indicates we are obtaining some learning of the dataset. Interestingly enough when playing with multiple sizes of the hidden layer of my neural network only at a size of ~1000 nodes did neural network achieve 61% accuracy, with anything smaller the accuracy achieved stayed constant at ~39% (worse than just randomly guessing!!!!). 

A 1% increase in prediction accuracy can be achieved when I use rmsprop as my gradient function. 

Next we will see how pre-processing the input alters results. 

When using the MinMaxScaler from the sklearn package (manual page found [here](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html)).
This function scales and translates each feature individually such that it is in the given between the range (0,1) on the training set. Oddly enough there was no difference when implementing pre-processing of inputs. I still received an accuracy of 61% on the validation set.

When submitting I received a weighted AUC of 0.826793 and passed both the agreement and correlation tests. However I rank 621/673 submission on the leaderboard so I clearly have a long way to go!