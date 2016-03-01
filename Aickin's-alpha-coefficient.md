#### Overview
The alpha coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It uses a maximum likelihood approach to estimate the probabilities of each rater assigning "hard to classify" items to each category.

#### MATLAB Functions
* [FAST_ALPHAA](https://github.com/jmgirard/mReliability/blob/master/FAST_ALPHAA.m) %Calculates alpha using an iterative algorithm

#### Formulas
Use the following formulas with two raters and multiple nominal categories.
Iterate _t_ until the difference between two consecutive alphas is less than some criterion (e.g., 0.001).
***
![p_o](http://i.imgur.com/KMPJyTH.png)

![p_kH_A1](http://i.imgur.com/7vu5ito.png)

![p_kH_B1](http://i.imgur.com/c7gaclh.png)

![p_c_t](http://i.imgur.com/6dkChjg.png)

![p_kH_Atp1](http://i.imgur.com/xOACXRV.png)

![p_kH_Btp1](http://i.imgur.com/3cRJMLx.png)

![a_tp1](http://i.imgur.com/WpGYPPz.png)
***
![p_kk](http://i.imgur.com/nCdERw1.png) is the proportion of items that both raters assigned to category ![k](http://i.imgur.com/PvlzGpA.png)

![p_k+](http://i.imgur.com/g8g4Lks.png) is the proportion of items that rater 1 assigned to category ![k](http://i.imgur.com/PvlzGpA.png)

![p_+k](http://i.imgur.com/nkhD6KZ.png) is the proportion of items that rater 2 assigned to category ![k](http://i.imgur.com/PvlzGpA.png)


#### References
1. Aickin, M. (1990). Maximum likelihood estimation of agreement in the constant predictive probability model, and its relation to Cohen's kappa. Biometrics, 46, 293–302.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.