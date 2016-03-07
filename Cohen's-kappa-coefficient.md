#### Overview
The kappa coefficient is a [[chance-adjusted index]] for the reliability of categorical measurements. It is thus meant to equal the ratio of "observed nonchance-agreement" to "possible nonchance-agreement" and to answer the question: how often did the raters agree when they weren't guessing?

The kappa coefficient estimates chance agreement using an individual-distribution-based approach. Specifically, it assumes that raters engage in a chance-based process to determine whether to classify each item randomly or deliberately prior to inspecting it. It assumes that the likelihood of raters randomly assigning an item to the same category is based on the product of raters' individual distributions for each category.

Zhao et al. (2012) described these assumptions using the following metaphor (in the case of two categories for simplicity). Each rater has an individual "quota" for how many items he or she must assign to each category. He or she then places two sets of marbles into an unshared urn, where each set corresponds to one of the two categories. Each set has a number of marbles corresponding to its category's quota and has its own color. For each item, each rater draws a marble randomly from his or her urn, notes its color, and then puts it back. If both raters drew the same color, then both raters classify that item randomly by classifying it into the category that corresponds to the color that was drawn (without inspecting the item at all). Only if the raters drew different colors would they classify the item deliberately by inspecting the item and comparing its features to the established category membership criteria. Each rater keeps track of the number of items he or she has assigned to each category; whenever a coder reaches his or her quota for a category, he or she stops drawing from the urn and begins classifying all items to the other category in order to meet its quota.

#### History
Cohen (1960) proposed the kappa coefficient as an alternative to [[Scott's pi coefficient]] for estimating the reliability of two raters using nominal categories. Cohen (1968) then extended the kappa coefficient to accommodate a [[weighting scheme]] and Conger (1980) extended it to accommodate any number of raters. Gwet (2014) fully generalized it to accommodate multiple raters, multiple categories, any [[weighting scheme]], and missing data. It is worth noting that Rogot & Goldberg's (1966) A_2 coefficient is equivalent to Cohen's kappa coefficient.

#### MATLAB Functions
* [FAST_KAPPA](https://github.com/jmgirard/mReliability/blob/master/FAST_KAPPA.m) %Calculates kappa using simplified formulas
* [FULL_KAPPA](https://github.com/jmgirard/mReliability/blob/master/FULL_KAPPA.m) %Calculates kappa using generalized formulas

#### Simplified Formulas
Use these formulas with two observers and two (dichotomous) categories:
***
![p_o](http://i.imgur.com/9qJE9Ts.png)

![p_c](http://i.imgur.com/zYN2hCB.png)

![kappa](http://i.imgur.com/Oil9hj5.png)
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
![rstar_ik](http://i.imgur.com/c6LRZyp.png)

![p_o](http://i.imgur.com/GN90ZSq.png)

![p_gk](http://i.imgur.com/IjSPFoJ.png)

![pbar_+k](http://i.imgur.com/GdQItpY.png)

![ssq_kl](http://i.imgur.com/dtQKjVu.png)

![p_c](http://i.imgur.com/iP67wyr.png)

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
1. Uebersax, J. S. (1982). A design-independent method for measuring the reliability of psychiatric diagnosis. _Journal of Psychiatric Research, 17_(4), 335–342.
1. Zhao, X., Liu, J. S., & Deng, K. (2012). Assumptions behind inter-coder reliability indices. In C. T. Salmon (Ed.), Communication Yearbook (pp. 418–480). Routledge.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.