In response to viewing [this](https://www.kaggle.com/rakhlin/abcde) article on the discussion threads I became interested in understanding what this method was doing, from a ML perspective. Additionally two of the top three competitors used this idea of combining strong and weak classifiers by raising the strong classifier to a very high power. This details my attempt to recreate such methods and see how well I can perform. 

I built two seperate models testing this. One was a combination of a simple NN and XGBoost model. I weighted my NN with X and my XGBoost with X and raised my XGBoost to a relatively large power. I 

Following a similar template provided on the discussion forum I attempted to recreate this same idea, but without much success :( ...
My model consisted of an average of 5 Neural Networks where the weighted predictions was raised to a large power (~30). I then combined this estimation with a bunch of random noise ( randomly generated numbers on the scale from 0 to 1). The performance of this NN was also quite poor. My best submission score (was not able to fully explore weight and exponentiating parameters), was a paltry 0.933798, far worse than I have performed previously with any of my models. 

[This](http://blog.kaggle.com/2015/11/23/flavour-of-physics-winners-interview-3rd-place-josef-slavicek/) article provides some discussion on the idea of raising a strong classifier to a very high power. 

The following is a simplified explanation of the idea behind this process: 

"
_Raising a number 0 < x < 1 to a large power practically zeroes it, unless this number is very close to 1. When the strong classifier is very sure in its prediction you keep it, otherwise you substitute it (via summation) with weak classifier. You can substitute it even with noise, as I did with almost same result. Weak classifier matters close to nothing. Why does it work? Because of metric ROC. With this summation you separate predictions into 2 categories: '1's of the data channel get predicted by strong classifier, all other ('0' of data channel and '0'/'1' of control) get predicted by weak/noise classifier. For ROC only ranging matters (if all '0' get lower predictions than all '1' then ROC=1; their absolute values don't matter at all) Besides, '0'/'1' of control channel do not contribute to the score at all._
"