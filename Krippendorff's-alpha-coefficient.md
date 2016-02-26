#### Overview
The alpha coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It estimates chance agreement using an average-distribution-based approach. Like [[Scott's pi coefficient]], it assumes that observers have a conspired "quota" for each category that they work together to meet. However, unlike pi, it also attempts to correct for sample size and yields a higher reliability score than the pi coefficient when the reliability experiment includes fewer items.

#### MATLAB Functions
* [FAST_ALPHAK](https://github.com/jmgirard/mReliability/blob/master/FAST_ALPHAK.m) %Calculates alpha using simplified formulas
* [FULL_ALPHAK](https://github.com/jmgirard/mReliability/blob/master/FULL_ALPHAK.m) %Calculates alpha using generalized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/9qJE9Ts.png)

![m_1](http://i.imgur.com/xomYqF1.png)

![m_2](http://i.imgur.com/t1jcdKj.png)

![p_c](http://i.imgur.com/dszfXZ6.png)

![alpha](http://i.imgur.com/4yMMTRh.png)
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
![rstar_ik](http://i.imgur.com/lTaBbME.png)

![p'_o](http://i.imgur.com/ePwOBnL.png)

![rbar](http://i.imgur.com/mrEquPk.png)

![epsilon_n](http://i.imgur.com/5nGToQL.png)

![p_o](http://i.imgur.com/pSUMaWo.png)

![pi_k](http://i.imgur.com/VkMG19m.png)

![p_c](http://i.imgur.com/6z79dtw.png)

![alpha](http://i.imgur.com/o5LD6i7.png)
***
![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more raters

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

#### References
1. Krippendorff, K. (1970). Estimating the reliability, systematic error and random error of interval data. _Educational and Psychological Measurement, 30_(1), 61–70.
1. Krippendorff, K. (1980). Content analysis: An introduction to its methodology. Newbury Park, CA: Sage Publications.
1. Hayes, A. F., & Krippendorff, K. (2007). Answering the call for a standard reliability measure for coding data. _Communication Methods and Measures, 1_(1), 77–89.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.