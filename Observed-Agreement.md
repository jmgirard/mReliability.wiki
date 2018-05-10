#### Overview
Observed agreement is perhaps the most straight-forward way to quantify the reliability of categorical measurements. It quantifies the amount of observed agreement (i.e., objects that pairs of raters assigned to the same or similar categories) divided by the amount of possible agreement (i.e., objects that pairs of raters could have assigned to the same categories).

#### History
Observed agreement, especially in its simplified form, has been in use for a long time and has been given many different names. Many fields call it "accuracy" or "performance". Rogot & Goldberg (1966) called it the "index of crude agreement." The idea of calculating observed agreement using the "mean pairs" approach was described by Armitage et al. (1966).

#### MATLAB Functions
* [mAGREE](https://github.com/jmgirard/mReliability/blob/master/mAGREE.m) %Calculates agreement using vectorized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/9qJE9Ts.png)

***
![n_11](http://i.imgur.com/VxfJ5ao.png) is the number of items both raters assigned to category 1

![n_22](http://i.imgur.com/DbcHAx6.png) is the number of items both raters assigned to category 2

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

![Contingency Table](http://i.imgur.com/6qySGlq.png)

#### Generalized Formulas
Use these formulas with multiple raters, multiple categories, and any [[weighting scheme]]:
***
![rstar_ik](http://i.imgur.com/i37NaI0.png)

![p_o](http://i.imgur.com/s7cBzvp.png)

***
![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more raters

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

#### References
1. Rogot, E., & Goldberg, I. D. (1966). A proposed index for measuring agreement in test-retest studies. _Journal of Chronic Diseases, 19_(9), 991–1006.
1. Armitage, P., Blendis, L. M., & Smyllie, H. C. (1966). The measurement of observer disagreement in the recording of signs. _Journal of the Royal Statistical Society, 129_(1), 98–109.
1. Zhao, X., Liu, J. S., & Deng, K. (2012). Assumptions behind inter-coder reliability indices. In C. T. Salmon (Ed.), Communication Yearbook (pp. 418–480). Routledge.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.