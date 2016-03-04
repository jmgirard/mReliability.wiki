#### Overview
The pi coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It is thus meant to equal the ratio of "observed nonchance-agreement" to "possible nonchance-agreement" and to answer the question: how often did the raters agree when they weren't guessing?

The pi coefficient estimates chance agreement using an average-distribution-based approach. Specifically, it assumes that raters engage in a chance-based process to determine whether to classify each item randomly or deliberately prior to inspecting it. It assumes that the likelihood of raters randomly assigning an item to the same category is based on the product of raters' average distributions for each category.

Zhao et al. (2012) described these assumptions using the following metaphor (in the case of two categories for simplicity). All raters have a shared "quota" for how many items they must, on average, assign to each category. One rater then places two sets of marbles into a shared urn, where each set corresponds to one of the two categories. Each set has a number of marbles corresponding to its category's quota and has its own color. For each item, each rater draws a marble randomly from the urn, notes its color, and then puts it back. If both raters drew the same color, then both raters classify that item randomly by classifying it into the category that corresponds to the color that was drawn (without inspecting the item at all). Only if the raters drew different colors would they classify the item deliberately by inspecting the item and comparing its features to the established category membership criteria. Each rater keeps track of the number of items he or she has assigned to each category; whenever a coder reaches his or her quota for a category, he or she stops drawing from the urn and begins classifying all items to the other category in order to meet its quota.

#### History
Scott (1955) proposed the pi coefficient to estimate the reliability of two raters assigning items to nominal categories. Fleiss (1971) extended the pi coefficient to accommodate multiple raters. Then, Gwet (2014) generalized the pi coefficient to accommodate multiple raters, any [[weighting scheme]], and missing data. The generalized formulas provided here, and instantiated in the [FULL_PI](https://github.com/jmgirard/mReliability/blob/master/FULL_PI.m) function, correspond to Gwet's formulation (which he refers to as the generalized Fleiss' kappa coefficient). It is also worth noting that several other reliability indices are equivalent to Scott's pi coefficient including Siegel & Castellan's (1988) revised kappa coefficient and Byrt, Bishop, and Carlin's (1993) bias-adjusted kappa coefficient.

#### MATLAB Functions
* [FAST_PI](https://github.com/jmgirard/mReliability/blob/master/FAST_PI.m) %Calculates pi using simplified formulas
* [FULL_PI](https://github.com/jmgirard/mReliability/blob/master/FULL_PI.m) %Calculates pi using generalized formulas

#### Simplified Formulas
Use these formulas with two raters and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/9qJE9Ts.png)

![m_1](http://i.imgur.com/xomYqF1.png)

![m_2](http://i.imgur.com/t1jcdKj.png)

![p_c](http://i.imgur.com/bbAP7bm.png)

![pi](http://i.imgur.com/Y5c7Kew.png)
***
![n_11](http://i.imgur.com/VxfJ5ao.png) is the number of items both raters assigned to category 1

![n_22](http://i.imgur.com/DbcHAx6.png) is the number of items both raters assigned to category 2

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

![n_1+](http://i.imgur.com/GNZ1IrQ.png) is the number of items rater 1 assigned to category 1

![n_2+](http://i.imgur.com/OMOik6d.png) is the number of items rater 1 assigned to category 2

![n_+1](http://i.imgur.com/P79bqr1.png) is the number of items rater 2 assigned to category 1

![n_+2](http://i.imgur.com/fI6BUYZ.png) is the number of items rater 2 assigned to category 2

![Contingency Table](http://i.imgur.com/6qySGlq.png)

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