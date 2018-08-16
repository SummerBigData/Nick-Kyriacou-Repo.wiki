In response to viewing [this](https://www.kaggle.com/rakhlin/abcde) article on the discussion threads I became interested in understanding what this method was doing, from a ML perspective. Additionally two of the top three competitors used this idea of combining strong and weak classifiers by raising the strong classifier to a very high power. This details my attempt to recreate such methods and see how well I can perform. 

I built two seperate models testing this. One was a combination of a simple NN and XGBoost model. I weighted my NN with X and my XGBoost with X and raised my XGBoost to a relatively large power. Mention current results.


My second model consisted of an average of 5 Neural Networks where the weighted predictions was raised to a large power (~30). I think combined this estimation with a bunch of random noise ( randomly generated numbers on the scale from 0 to 1).

[This](http://blog.kaggle.com/2015/11/23/flavour-of-physics-winners-interview-3rd-place-josef-slavicek/) article provides some discussion on the idea of raising a strong classifier to a very high power. 