Let
* x[1..n] be decision variables representing observations
* y[1..n] be decision variables representing observations
* c be a (real valued) decision variable 

COVARIANCE(x,y,c) holds iff c is the [covariance](https://en.wikipedia.org/wiki/Covariance) of x and y.

Class [Covariance](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/deviation/Covariance.java) implements decompositions of COVARIANCE.

Class [CovarianceTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/deviation/CovarianceTest.java) provides a test suite.