#### Overview
The alpha coefficient is an index of the reliability between two raters making categorical measurements. It assumes that the population of items includes two distinct sub-populations: easy-to-classify items and hard-to-classify items. It assumes that all easy-to-classify items are agreed upon by both raters (i.e., without error) and that all hard-to-classify items are classified randomly by both raters (i.e., without knowledge).

Some hard-to-classify items will be randomly assigned to the same category by both raters; these items constitute chance agreements. The estimand (i.e., true population value) of alpha is the proportion of all items that are easy-to-classify. Since easy-to-classify items constitute non-chance agreements, the alpha coefficient is thus similar to a traditional [[chance-adjusted index]].

Because the distribution of easy-to-classify and hard-to-classify items are unknown in any given sample, the alpha coefficient uses either a log-linear quasi-independence model (simplified formulas) or a maximum likelihood approach (extended formulas) to estimate these distributions. The maximum likelihood approach is based on the aforementioned assumptions and the [Bayes' rule](https://en.wikipedia.org/wiki/Bayes'_rule) from probability theory. Usage of the Bayes' rule follows from the assumption that class distributions for hard-to-classify items are independent between raters.

#### MATLAB Functions
* [FAST_ALPHAA](https://github.com/jmgirard/mReliability/blob/master/FAST_ALPHAA.m) %Calculates alpha using simplified formulas
* [FULL_ALPHAA](https://github.com/jmgirard/mReliability/blob/master/FULL_ALPHAA.m) %Calculates alpha using extended formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/nydCl4h.png)

![OR](http://i.imgur.com/3qJ7aO8.png)

![alpha](http://i.imgur.com/5J18A7H.png)
***

#### Extended Formulas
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
1. Aickin, M. (1990). Maximum likelihood estimation of agreement in the constant predictive probability model, and its relation to Cohen's kappa. _Biometrics, 46_, 293–302.
1. Guggenmoos-Holzmann, I. (1996). The meaning of kappa: Probabilistic concepts of reliability and validity revisited. _Journal of Clinical Epidemiology, 49_(7), 775–782.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.