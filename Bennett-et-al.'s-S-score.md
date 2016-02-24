#### Overview
The S score is a [[chance-adjusted index]] for the reliability of categorical measurements. It estimates chance agreement using a category-based approach. Specifically, it estimates the probability of observers agreeing at random as the inverse of the number of possible categories. It thus assumes that observers have an equal chance of selecting any given category at random.

#### History
Coming soon...

#### MATLAB Functions
* [FAST_S](https://github.com/jmgirard/mReliability/blob/master/FAST_S.m) %Calculates S using simplified formulas
* [FULL_S](https://github.com/jmgirard/mReliability/blob/master/FULL_S.m) %Calculates S using generalized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/9qJE9Ts.png)

![p_c](http://i.imgur.com/CgosW1I.png)

![S](http://i.imgur.com/KLvgPDc.png)
***
![n_11](http://i.imgur.com/VxfJ5ao.png) is the number of items both raters assigned to category ![k_1](http://i.imgur.com/j50Nz6U.png)

![n_22](http://i.imgur.com/DbcHAx6.png) is the number of items both raters assigned to category ![k_2](http://i.imgur.com/B0hD7Eb.png)

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

![n_1+](http://i.imgur.com/GNZ1IrQ.png) is the number of items rater ![r_1](http://i.imgur.com/JzaePTg.png) assigned to category ![k_1](http://i.imgur.com/j50Nz6U.png)

![n_2+](http://i.imgur.com/OMOik6d.png) is the number of items rater ![r_1](http://i.imgur.com/JzaePTg.png) assigned to category ![k_2](http://i.imgur.com/B0hD7Eb.png)

![n_+1](http://i.imgur.com/P79bqr1.png) is the number of items rater ![r_2](http://i.imgur.com/QHUgLKs.png) assigned to category ![k_1](http://i.imgur.com/j50Nz6U.png)

![n_+2](http://i.imgur.com/fI6BUYZ.png) is the number of items rater ![r_2](http://i.imgur.com/QHUgLKs.png) assigned to category ![k_2](http://i.imgur.com/B0hD7Eb.png)

![Contingency Table](http://i.imgur.com/NyxuYpq.png)

#### Generalized Formulas
Use these formulas with multiple raters, multiple categories, and any [[weighting scheme]]:
***
![Generalized formulas for the S score](http://i.imgur.com/i37NaI0.png)

![Generalized formulas for the S score](http://i.imgur.com/s7cBzvp.png)

![Generalized formulas for the S score](http://i.imgur.com/e2o6YBK.png)

![Generalized formulas for the S score](http://i.imgur.com/lZ9Wiu1.png)
***
![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more raters

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

#### References
1. Bennett, E. M., Alpert, R., & Goldstein, A. C. (1954). Communication through limited response questioning. _The Public Opinion Quarterly, 18_(3), 303–308.
1. Guilford, J. P. (1963). Preparation of item scores for the correlations between persons in a Q factor analysis. _Educational and Psychological Measurement, 23_(1), 13–22.
1. Maxwell, A. E. (1977). Coefficients of agreement between observers and their interpretation. _The British Journal of Psychiatry, 130_, 79–83.
1. Janson, S., & Vegelius, J. (1979). On generalizations of the G index and the phi coefficient to nominal scales. _Multivariate Behavioral Research, 14_(2), 255–269.
1. Brennan, R. L., & Prediger, D. J. (1981). Coefficient Kappa: Some uses, misuses, and alternatives. _Educational and Psychological Measurement, 41_(3), 687–699.
1. Byrt, T., Bishop, J., & Carlin, J. B. (1993). Bias, prevalence and kappa. _Journal of Clinical Epidemiology, 46_, 423–429.
1. Potter, W. J., & Levine-Donnerstein, D. (1999). Rethinking validity and reliability in content analysis. _Journal of Applied Communication Research, 27_(3), 258–284.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.