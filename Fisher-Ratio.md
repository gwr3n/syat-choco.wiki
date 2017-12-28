[Fisher’s ratio statistic](https://en.wikipedia.org/wiki/F-test) is widely used to compare variances of two normally distributed populations under the null hypothesis that variances are equal.

Let
* x[1..n] be decision variables representing observations
* y[1..n] be decision variables representing observations
* s be a (real valued) decision variable 

FisherRatioStatistic(x,y,s) holds iff s=VARIANCE[x]/VARIANCE[y].

Class [FisherRatioStatistic](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/statistical/fisherratio/FisherRatioStatistic.java) implements decompositions of FisherRatioStatistic.

Class [FisherRatioStatisticTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/statistical/fisherratio/FisherRatioStatisticTest.java) provides a test suite.