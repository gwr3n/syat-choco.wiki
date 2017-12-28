Let
* x[1..n] be decision variables representing observations
* y[1..n] be decision variables representing observations
* v be a (real valued) decision variable 

POOLED_VARIANCE(x,y,v) holds iff v is the [pooled variance](https://en.wikipedia.org/wiki/Pooled_variance) of x and y.

Class [PooledVariance](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/deviation/PooledVariance.java) implements decompositions of POOLED_VARIANCE.

Class [PooledStandardDeviation](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/deviation/PooledStandardDeviation.java) implements decompositions of POOLED_STANDARD_DEVIATION --- note that the pooled standard deviation the square root of pooled variance.

Class [PooledStandardDeviationTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/deviation/PooledStandardDeviationTest.java) provides a test suite.