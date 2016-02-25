#### Overview
The gamma coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It estimates chance agreement using a hybrid (category- and average-distribution-based) approach. It is also called Gwet's agreement coefficient (AC1 when [[nominal|weighting scheme]] and AC2 when [[non-nominal|weighting scheme]]).

#### MATLAB Functions
* [FAST_GAMMA](https://github.com/jmgirard/mReliability/blob/master/FAST_GAMMA.m) %Calculate gamma using simplified formulas
* [FULL_GAMMA](https://github.com/jmgirard/mReliability/blob/master/FULL_GAMMA.m) %Calculate gamma using generalized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/9qJE9Ts.png)

![m_1](http://i.imgur.com/xomYqF1.png)

![m_2](http://i.imgur.com/t1jcdKj.png)

![p_c](http://i.imgur.com/lZpjgNe.png)

![gamma](http://i.imgur.com/vfgmXww.png)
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
![rstar_ik](http://i.imgur.com/uDqjxvv.png)

![p_o](http://i.imgur.com/D4fp88G.png)

![T_w](http://i.imgur.com/SY5gurZ.png)

![pi_k](http://i.imgur.com/cRF4dX6.png)

![p_c](http://i.imgur.com/aaIMb9D.png)

![gamma](http://i.imgur.com/vfgmXww.png)
***
![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more raters

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

#### References
1. Gwet, K. L. (2008). Computing inter-rater reliability and its variance in the presence of high agreement. _The British Journal of Mathematical and Statistical Psychology, 61_(1), 29–48.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.