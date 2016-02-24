#### Overview
The pi coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It estimates chance agreement using a distribution-based approach. It assumes that observers have a conspired "quota" for each category that they work together to meet. 

#### History
Scott (1955) proposed his "pi" coefficient to estimate the reliability of two raters assigning items to nominal categories. In his "kappa" coefficient, Fleiss (1971) extended Scott's formula to accommodate multiple raters. The Fleiss' kappa coefficient, in turn, was generalized by Gwet (2014) to accommodate any [[weighting scheme]] and missing data. The generalized formulas provided here, as well as instantiated in the [FULL_PI](https://github.com/jmgirard/mReliability/blob/master/FULL_PI.m) function, correspond to Gwet's formulation of Fleiss' kappa coefficient. Because of their equivalence with simple data, and the lineage, I refer to it here as the generalized Scott's pi coefficient. It is also worth noting that several other reliability indices are equivalent to Scott's pi coefficient including Siegel & Castellan's (1988) revised kappa coefficient and Byrt, Bishop, and Carlin's (1993) bias-adjusted kappa coefficient.

#### MATLAB Functions
* [FAST_PI](https://github.com/jmgirard/mReliability/blob/master/FAST_PI.m) %Calculates pi using simplified formulas
* [FULL_PI](https://github.com/jmgirard/mReliability/blob/master/FULL_PI.m) %Calculates pi using generalized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![pi](http://i.imgur.com/GCUnSEl.png)

![pi](http://i.imgur.com/g8FOAte.png)

![pi](http://i.imgur.com/rR5bNCq.png)

![pi](http://i.imgur.com/bbAP7bm.png)

![pi](http://i.imgur.com/Y5c7Kew.png)
***
![a](http://i.imgur.com/2b0x0r1.png) is the number of items both raters assigned to the first category

![d](http://i.imgur.com/Q8l80mD.png) is the number of items both raters assigned to the second category

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

![f_1](http://i.imgur.com/ZELISpS.png) is the number of items rater A assigned to category 1

![f_2](http://i.imgur.com/7ZybiK6.png) is the number of items rater A assigned to category 2

![g_1](http://i.imgur.com/7yBvf2s.png) is the number of items rater B assigned to category 1

![g_2](http://i.imgur.com/DComozk.png) is the number of items rater B assigned to category 2

![Contingency Table](http://i.imgur.com/jwLTb6f.png)

#### Generalized Formulas
Use these formulas with multiple raters, multiple categories, and any [[weighting scheme]]:
***
![pi](http://i.imgur.com/wQwJH5Y.png)

![pi](http://i.imgur.com/TsqvkXG.png)

![pi](http://i.imgur.com/ozIYWLC.png)

![pi](http://i.imgur.com/C6KvqaM.png)

![pi](http://i.imgur.com/lJzQark.png)
***
![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more raters

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

#### References
1. Scott, W. A. (1955). Reliability of content analysis: The case of nominal scaling. _Public Opinion Quarterly, 19_(3), 321–325.
1. Fleiss, J. L. (1971). Measuring nominal scale agreement among many raters. _Psychological Bulletin, 76_(5), 378–382.
1. Siegel, S., & Castellan, N. J. (1988). Nonparametric statistics for the behavioural sciences. New York, NY: McGraw-Hill.
1. Byrt, T., Bishop, J., & Carlin, J. B. (1993). Bias, prevalence and kappa. _Journal of Clinical Epidemiology, 46_, 423–429.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.