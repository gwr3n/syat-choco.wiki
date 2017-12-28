Let
* x[1..n] be decision variables representing observations
* e be a (real valued) decision variable 

STANDARD_ERROR(x,e) holds iff e is the [standard error](https://en.wikipedia.org/wiki/Standard_error) of x[1..n].

Class [StandardError](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/deviation/StandardError.java) implements decompositions of STANDARD_ERROR.

Class [StandardErrorTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/deviation/StandardErrorTest.java) provides a test suite.