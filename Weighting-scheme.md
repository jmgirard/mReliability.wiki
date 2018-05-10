#### Overview
Weighting schemes allow raters to gain partial credit for partial agreements. Weights are stored in a square matrix of size q, where q is the number of possible categories. Values in this matrix can be indexed by w_kl where k is the category assigned by the first rater and l is the category assigned by the second rater. Weights range from 0 to 1, where 0 represents no credit and 1 represents full credit. Full credit is always assigned on the diagonal (i.e., when k = l).

The provided tables are examples for when the number of possible categories is five (q=5). Do not use these example weights if the number of possible categories is a number different from five.

#### Identity Weights
Identity weights are identity matrices and are useful when categories are distinct and unordered (i.e., nominal).

![identity](http://i.imgur.com/653Jtc3.png)



#### Ordinal Weights
Ordinal weights involve the ratio of pairwise combinations.

![M_kl](http://i.imgur.com/QcTjYzA.png)

![ordinal](http://i.imgur.com/p5LfGqJ.png)

![ordinal](http://i.imgur.com/0SDSRxL.png)

#### Interval Weights
Interval (i.e., linear) weights are equal to 1 minus the distance between the categories divided by the maximum distance between any two possible categories. Here | . | represents the absolute value function. The denominator represents the maximum distance between any two categories.

![interval](http://i.imgur.com/lzh5JEH.png)

![interval](http://i.imgur.com/3aZdlZZ.png)

#### Ratio Weights
Ratio weights evaluate the differences between scores relative to their magnitudes.

![ratio](http://i.imgur.com/TTtDvhz.png)

![ratio](http://i.imgur.com/KtA7qCz.png)

#### References
1. Cohen, J. (1968). Weighted kappa: Nominal scale agreement with provision for scaled disagreement or partial credit. _Psychological Bulletin, 70_(4), 213–220.
1. Krippendorff, K. (1980). Content analysis: An introduction to its methodology. Newbury Park, CA: Sage Publications.
1. Gwet, K. L. (2014). Handbook of inter-rater reliability: The definitive guide to measuring the extent of agreement among raters (4th ed.). Gaithersburg, MD: Advanced Analytics.