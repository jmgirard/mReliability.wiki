#### Overview
The inter-class correlation coefficient (i.e., Pearson’s r) is used to measure the relation between measurements that share neither their metric nor variance. Intraclass correlation coefficients (i.e., ICCs), on the other hand, are used to measure the relationship among variables of a common class, which share both their metric and variance. Common examples of ICCs include twin correlations, Cronbach’s alpha, heritability coefficients, and measures of reliability. This latter category will be our focus here.

All ICCs attempt to partition the variance in a set of measurements according to sources. Although techniques from Generalizability theory can be used to accommodate any number of sources, we focus on ICCs that accommodate two sources of systematic variance (i.e., two-way models) as these are commonly applicable to reliability analysis. One source of systematic variance is always present: the random sampling of objects of measurement. This variance is typically represented as variance across rows of a table in which each row corresponds to the data from a single object of measurement (e.g., participant or observation). Another source of variance that is almost always present in reliability contexts is the random (or fixed) sampling of measurements. This variance is typically represented as variance across columns of a table in which each column corresponds to the data from a single measurement provider (e.g., observer or instrument). The values in such tables can be conveniently indexed using matrix notation where each object of measurement i∈[1,n] and each measurement provider j∈[1,k]. The measurement of object i from provider j is thus indexed x_ij (see below).

The basic logic of the variance partitioning in an ICC for reliability analysis is that, if reliability is good, then the variance between rows (i.e., objects) should constitute a relatively large amount of the total variance in measurements. Thus, the other sources of variance should constitute a relatively small amount of the total variance. Reliability can be quantified as the proportion of the total “relevant” variance that is between rows (σ_r^2). Different ICCs include different sources of variance in their denominators and can be used based on which sources are deemed “relevant.” All two-way ICCs include residual variance in the denominator (σ_e^2) and some also include the variance between columns (e.g., observers) (σ_c^2) and the row-by-column interaction effect (σ_rc^2). The different ICCs will be discussed next.


#### History
Coming soon...

#### MATLAB Functions
* [ICC_A_1](https://github.com/jmgirard/mReliability/blob/master/ICC_A_1.m) %Calculates the single-score absolute agreement ICC
* [ICC_A_k](https://github.com/jmgirard/mReliability/blob/master/ICC_A_k.m) %Calculates the average-score absolute agreement ICC
* [ICC_C_1](https://github.com/jmgirard/mReliability/blob/master/ICC_C_1.m) %Calculates the single-score consistency ICC
* [ICC_C_k](https://github.com/jmgirard/mReliability/blob/master/ICC_C_k.m) %Calculates the average-score consistency ICC

#### Formulas
***
![ICC_A_1](http://i.imgur.com/A7un1Cb.png)

![ICC_A_k](http://i.imgur.com/7iwO970.png)

![ICC_C_1](http://i.imgur.com/w7KhNST.png)

![ICC_C_k](http://i.imgur.com/UsVTky3.png)
***
![MS_R](http://i.imgur.com/7GRMBkU.png) is the mean square for rows (i.e., items)

![MS_C](http://i.imgur.com/nx2XNVq.png) is the mean square for columns (i.e., raters)

![MS_E](http://i.imgur.com/W1pL2NI.png) is the mean square error

![k](http://i.imgur.com/PvlzGpA.png) is the number of raters

![n](http://i.imgur.com/DbjBwBh.png) is the number of items

#### References
* Shrout, P. E., & Fleiss, J. L. (1979). Intraclass correlations: Uses in assessing rater reliability. _Psychological Bulletin, 86_(2), 420–428.
* McGraw, K. O., & Wong, S. P. (1996). Forming inferences about some intraclass correlation coefficients. _Psychological Methods, 1_(1), 30–46.