#### Information
The S score is a chance-adjusted index of reliability for categorical measurements. It estimates chance agreement using a category-based approach. Specifically, it estimates the probability of observers agreeing at random as the inverse of the number of possible categories. It thus assumes that observers have an equal chance of selecting any given category at random.

#### Functions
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

#### Equivalents
* ![G](http://i.imgur.com/sQ065PS.png) or Guilford's (1963) G coefficient
* ![RE](http://i.imgur.com/O6ISEh3.png) or Maxwell's (1977) Random error coefficient of agreement
* ![C](http://i.imgur.com/6okHYuZ.png) or Janson & Vegelius's (1979) C coefficient
* ![k_n](http://i.imgur.com/47vkFtl.png) or Brennan & Prediger's (1981) Free marginal kappa coefficient
* ![PABAK](http://i.imgur.com/jMzkWnL.png) or Byrt et al.'s (1993) Prevalence and bias adjusted kappa coefficient
* ![Pi_R](http://i.imgur.com/Of6fpol.png) or Potter & Levine-Donnerstein's (1999) Redefined pi coefficient

#### References
* Bennett, E. M., Alpert, R., & Goldstein, A. C. (1954). Communication through limited response questioning. _The Public Opinion Quarterly, 18_(3), 303–308.