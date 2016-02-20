#### Information
The S score is a chance-adjusted index of reliability for categorical measurements. It estimates chance agreement using a category-based approach. Specifically, it estimates the probability of observers agreeing at random as the inverse of the number of possible categories. It thus assumes that observers have an equal chance of selecting any given category at random.

#### Functions
* [FAST_S](https://github.com/jmgirard/mReliability/blob/master/FAST_S.m) %Calculates the standard S score
* [FULL_S](https://github.com/jmgirard/mReliability/blob/master/FULL_S.m) %Calculates the generalized S score

#### Standard Formulas (r=2, q>2, nominal)
![Standard formulas for the S score](http://i.imgur.com/DuFmcKC.png)

The standard formulas can only be used with nominal coding from two observers with no missing data. p_o is percent observed agreement, p_c is percent chance agreement, q is the total number of categories, and p_kk is the percentage of items that both coders assigned to category k.

#### Extended Formulas (r>2, q>2, nominal)
![Extended formulas for the S score](http://i.imgur.com/wLeE3Nd.png)

The extended formulas can be used with polychotomous coding from multiple observers with missing data allowed. 

![p_o](http://i.imgur.com/PkFIywD.png) is percent observed agreement

![p_c](http://i.imgur.com/Ky10akA.png) is percent chance agreement

![n'](http://i.imgur.com/7QJesLV.png) is the number of items that were coded by two or more observers

![q](http://i.imgur.com/6MhA8GI.png) is the total number of categories

![r_ik](http://i.imgur.com/DYjTS0U.png) is the number of observers that assigned item _i_ to category _k_

![r_i](http://i.imgur.com/ytPAYtb.png) is the number of observers that assigned item _i_ to any category

#### Generalized Formulas (r>2, q>2, weighted)
![Generalized formulas for the S score](http://i.imgur.com/WKR4oKP.png)

#### Equivalents
* [G] Guilford's (1963) G coefficient
* [RE] Maxwell's (1977) Random error coefficient of agreement
* [C] Janson & Vegelius's (1979) C coefficient
* [k_n] Brennan & Prediger's (1981) Free marginal kappa coefficient
* [PABAK] Byrt et al.'s (1993) Prevalence and bias adjusted kappa coefficient
* [Pi_R] Potter & Levine-Donnerstein's (1999) Redefined pi coefficient

#### References
* Bennett, E. M., Alpert, R., & Goldstein, A. C. (1954). Communication through limited response questioning. _The Public Opinion Quarterly, 18_(3), 303–308.