Let
* x[1..n] be decision variables representing observations
* m be a (real valued) decision variable 

MEAN(x,m) holds iff m is the [mean](https://en.wikipedia.org/wiki/Mean) of x[1..n].

Class [Mean](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/mean/Mean.java) implements decompositions of MEAN.

Class [MeanTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/mean/MeanTest.java) provides a test suite.