#### Overview
The agreement coefficient (AC) is a [[chance-adjusted index]] for the reliability of categorical measurements. It estimates chance agreement using a hybrid (i.e., category-based and distribution-based) approach.

#### History
Coming soon...

#### MATLAB Functions
* [FAST_AC](https://github.com/jmgirard/mReliability/blob/master/FAST_AC.m) %Calculate AC using simplified formulas
* [FULL_AC](https://github.com/jmgirard/mReliability/blob/master/FULL_AC.m) %Calculate AC using generalized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![AC](http://i.imgur.com/nJXM7AH.png)

![AC](http://i.imgur.com/nr98ojX.png)

![AC](http://i.imgur.com/YtAbQTD.png)

![AC](http://i.imgur.com/lZpjgNe.png)

![AC](http://i.imgur.com/6TAqU86.png)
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
![AC](http://i.imgur.com/uDqjxvv.png)

![AC](http://i.imgur.com/D4fp88G.png)

![AC](http://i.imgur.com/SY5gurZ.png)

![AC](http://i.imgur.com/cRF4dX6.png)

![AC](http://i.imgur.com/aaIMb9D.png)

![AC](http://i.imgur.com/pB5IOpJ.png)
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