Let
* x[1..n] be decision variables representing observations
* s be a (real valued) decision variable 

STANDARD_DEVIATION(x,s) holds iff s is the [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation) of x[1..n].

Class [StandardDeviation](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/deviation/StandardDeviation.java) implements decompositions of STANDARD_DEVIATION.

Class [StandardDeviationTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/deviation/StandardDeviationTest.java) provides a test suite.