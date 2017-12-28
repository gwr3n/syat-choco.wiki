Let
* x[1..n] be decision variables representing observations
* m be a (real valued) decision variable 

VARIANCE(x,m) holds iff m is the [variance](https://en.wikipedia.org/wiki/Variance) of x[1..n].

Class [Variance](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/deviation/Variance.java) implements decompositions of VARIANCE.

Class [VarianceTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/deviation/VarianceTest.java) provides a test suite.