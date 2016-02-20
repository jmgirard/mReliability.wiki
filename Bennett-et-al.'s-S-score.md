#### Index Information
The S score is one of the [[chance-adjusted indexes]] of reliability for categorical measurements. It estimates chance agreement using a category-based approach. Specifically, it estimates the probability of observers agreeing at random as the inverse of the number of possible categories. It thus assumes that observers have an equal chance of selecting any given category at random.

#### MATLAB Functions
* [FAST_S](https://github.com/jmgirard/mReliability/blob/master/FAST_S.m) %Calculates the standard S score
* [FULL_S](https://github.com/jmgirard/mReliability/blob/master/FULL_S.m) %Calculates the generalized S score

#### Standard Formulas
![Standard formulas for the S score](http://i.imgur.com/MYVZvxi.png)

![Standard formulas for the S score](http://i.imgur.com/q8g3cTR.png)

![Standard formulas for the S score](http://i.imgur.com/W5kxuJs.png)

Use these formulas with two observers, multiple categories, and a nominal scale.

![p_o](http://i.imgur.com/PkFIywD.png) is percent observed agreement

![p_c](http://i.imgur.com/Ky10akA.png) is percent chance agreement

![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![p_kk](http://i.imgur.com/SVgXjYy.png) is the percentage of items that both observers assigned to category ![k](http://i.imgur.com/PvlzGpA.png)

#### Extended Formulas
![Extended formulas for the S score](http://i.imgur.com/U6zsQRo.png)

![Extended formulas for the S score](http://i.imgur.com/NkTb2O6.png)

![Extended formulas for the S score](http://i.imgur.com/kOkB5hT.png)

Use these formulas with multiple observers, multiple categories, and a nominal scale.

![p_o](http://i.imgur.com/PkFIywD.png) is percent observed agreement

![p_c](http://i.imgur.com/Ky10akA.png) is percent chance agreement

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more observers

![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of observers that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of observers that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

#### Generalized Formulas
![Generalized formulas for the S score](http://i.imgur.com/i37NaI0.png)

![Generalized formulas for the S score](http://i.imgur.com/s7cBzvp.png)

![Generalized formulas for the S score](http://i.imgur.com/e2o6YBK.png)

![Generalized formulas for the S score](http://i.imgur.com/lZ9Wiu1.png)

Use these formulas with multiple observers, multiple categories, and any [[weighting scheme]].

![p_o](http://i.imgur.com/PkFIywD.png) is percent observed agreement

![p_c](http://i.imgur.com/Ky10akA.png) is percent chance agreement

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more observers

![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of observers that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of observers that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two observers assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of observers that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![rstar_{ik}](http://i.imgur.com/e73r92k.png) is the weighted sum of the ![r_il](http://i.imgur.com/Flr7Kur.png) for all categories

#### Original References
* Bennett, E. M., Alpert, R., & Goldstein, A. C. (1954). Communication through limited response questioning. _The Public Opinion Quarterly, 18_(3), 303–308.
* Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.

#### Equivalent Forms
1. Guilford, J. P. (1963). Preparation of item scores for the correlations between persons in a Q factor analysis. _Educational and Psychological Measurement, 23_(1), 13–22.

1. Maxwell, A. E. (1977). Coefficients of agreement between observers and their interpretation. _The British Journal of Psychiatry, 130_, 79–83.

1. Janson, S., & Vegelius, J. (1979). On generalizations of the G index and the phi coefficient to nominal scales. _Multivariate Behavioral Research, 14_(2), 255–269.

1. Brennan, R. L., & Prediger, D. J. (1981). Coefficient Kappa: Some uses, misuses, and alternatives. _Educational and Psychological Measurement, 41_(3), 687–699.

1. Byrt, T., Bishop, J., & Carlin, J. B. (1993). Bias, prevalence and kappa. _Journal of Clinical Epidemiology, 46_, 423–429.

1. Potter, W. J., & Levine-Donnerstein, D. (1999). Rethinking validity and reliability in content analysis. _Journal of Applied Communication Research, 27_(3), 258–284.