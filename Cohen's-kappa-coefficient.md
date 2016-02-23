#### Overview
The kappa coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It estimates chance agreement using a distribution-based approach. It assumes that observers have individual "quotas" for each category that they work on their own to meet. Furthermore, it assumes that these quotas can be generalized from each observer's observed distribution (e.g., if the coder assigned 90% of items to a category, then he or she must always assign 90% of items to that category).

#### History
Coming soon...

#### MATLAB Functions
* [FAST_KAPPA](https://github.com/jmgirard/mReliability/blob/master/FAST_KAPPA.m) %Calculates kappa using simplified formulas
* FULL_KAPPA %Calculates kappa using generalized formulas

#### Simplified Formulas
Use these formulas with two observers and two (dichotomous) categories:
***
![kappa](http://i.imgur.com/xX1DFVp.png)

![kappa](http://i.imgur.com/sAr4vLZ.png)

![kappa](http://i.imgur.com/Oil9hj5.png)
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
![kappa](http://i.imgur.com/c6LRZyp.png)

![kappa](http://i.imgur.com/GN90ZSq.png)

![kappa](http://i.imgur.com/IjSPFoJ.png)

![kappa](http://i.imgur.com/aChEZ5e.png)

![kappa](http://i.imgur.com/zwMYVKB.png)

![kappa](http://i.imgur.com/NvTNJJv.png)

![kappa](http://i.imgur.com/zX4AAf4.png)
***
![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more raters

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

![n_gk](http://i.imgur.com/TkO5k5r.png) is the number of items that rater ![g](http://i.imgur.com/ONT5NZB.png) assigned to category ![k](http://i.imgur.com/PvlzGpA.png)

![n_g](http://i.imgur.com/d4G2cjf.png) is the number of items that rater ![g](http://i.imgur.com/ONT5NZB.png) assigned to any category

![r](http://i.imgur.com/dfUuvFp.png) is the total number of raters

#### References
1. Cohen, J. (1960). A coefficient of agreement for nominal scales. _Educational and Psychological Measurement, 20_(1), 37–46.
1. Rogot, E., & Goldberg, I. D. (1966). A proposed index for measuring agreement in test-retest studies. _Journal of Chronic Diseases, 19_(9), 991–1006.
1. Cohen, J. (1968). Weighted kappa: Nominal scale agreement with provision for scaled disagreement or partial credit. _Psychological Bulletin, 70_(4), 213–220.
1. Conger, A. J. (1980). Integration and generalization of kappas for multiple raters. _Psychological Bulletin, 88_(2), 322–328.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.