#### Index Information
Coming soon...

#### MATLAB Functions
* [FAST_KAPPA](https://github.com/jmgirard/mReliability/blob/master/FAST_KAPPA.m) %Calculates the simplified kappa coefficient
* FULL_KAPPA %Calculates the generalized kappa coefficient

#### Simplified Formulas
![kappa](http://i.imgur.com/xX1DFVp.png)

![kappa](http://i.imgur.com/sAr4vLZ.png)

![kappa](http://i.imgur.com/Oil9hj5.png)

Use these formulas with two observers and two categories (dichotomous).

![p_o](http://i.imgur.com/PkFIywD.png) is percent observed agreement

![a](http://i.imgur.com/2b0x0r1.png) is the number of items both raters assigned to the first category

![d](http://i.imgur.com/Q8l80mD.png) is the number of items both raters assigned to the second category

![n](http://i.imgur.com/DbjBwBh.png) is the total number of items

![p_c](http://i.imgur.com/Ky10akA.png) is percent chance agreement

![f_1](http://i.imgur.com/ZELISpS.png) is the number of items rater A assigned to category 1

![f_2](http://i.imgur.com/7ZybiK6.png) is the number of items rater A assigned to category 2

![g_1](http://i.imgur.com/7yBvf2s.png) is the number of items rater B assigned to category 1

![g_2](http://i.imgur.com/DComozk.png) is the number of items rater B assigned to category 2

![Contingency Table](http://i.imgur.com/jwLTb6f.png)

#### Generalized Formulas
![kappa](http://i.imgur.com/c6LRZyp.png)

![kappa](http://i.imgur.com/GN90ZSq.png)

![kappa](http://i.imgur.com/IjSPFoJ.png)

![kappa](http://i.imgur.com/aChEZ5e.png)

![kappa](http://i.imgur.com/zwMYVKB.png)

![kappa](http://i.imgur.com/NvTNJJv.png)

![kappa](http://i.imgur.com/zX4AAf4.png)

Use these formulas with multiple raters, multiple categories, and any [[weighting scheme]].

![p_o](http://i.imgur.com/PkFIywD.png) is percent observed agreement

![p_c](http://i.imgur.com/Ky10akA.png) is percent chance agreement

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to any category

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![k](http://i.imgur.com/PvlzGpA.png)

![w_kl](http://i.imgur.com/x88isgZ.png) is the weight associated with two raters assigning an item to categories ![k](http://i.imgur.com/PvlzGpA.png) and ![l](http://i.imgur.com/hy18WYL.png)

![r_il](http://i.imgur.com/Flr7Kur.png) is the number of raters that assigned item ![i](http://i.imgur.com/BPUEIDh.png) to category ![l](http://i.imgur.com/hy18WYL.png)

![rstar_{ik}](http://i.imgur.com/e73r92k.png) is the weighted sum of the ![r_il](http://i.imgur.com/Flr7Kur.png) for all categories

![p_gk](http://i.imgur.com/8ht6lFW.png) is the proportion of items that rater ![g](http://i.imgur.com/ONT5NZB.png) assigned to category ![k](http://i.imgur.com/PvlzGpA.png)

![pbar_cdotk](http://i.imgur.com/lLOBgu4.png) is the average ![p_gk](http://i.imgur.com/8ht6lFW.png) across all raters

#### Original References
* Cohen, J. (1960). A coefficient of agreement for nominal scales. _Educational and Psychological Measurement, 20_(1), 37–46.
* Cohen, J. (1968). Weighted kappa: Nominal scale agreement with provision for scaled disagreement or partial credit. _Psychological Bulletin, 70_(4), 213–220.
* Conger, A. J. (1980). Integration and generalization of kappas for multiple raters. _Psychological Bulletin, 88_(2), 322–328.

#### Equivalent Forms
1. Rogot, E., & Goldberg, I. D. (1966). A proposed index for measuring agreement in test-retest studies. _Journal of Chronic Diseases, 19_(9), 991–1006.
