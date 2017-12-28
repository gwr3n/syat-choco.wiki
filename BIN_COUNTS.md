Let 
* x[1..n] be decision variables
* c[1..m] be decision variables
* b[1..m+1] be scalar values

BIN_COUNTS(x,c,b) holds iff c[j] is equal to the count of values assigned to x[1..n] which lie within interval [b[j],b[j+1]).

Class [BincountsDecompositions](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/bincounts/BincountsDecompositions.java) offers a selection of integer and real valued BIN_COUNTS decompositions that can be accessed from [IntConstraintFactorySt](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/IntConstraintFactorySt.java).

Class [BincountsTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/bincounts/BincountsTest.java) provides a test suite.