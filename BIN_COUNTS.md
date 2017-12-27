## BIN_COUNTS

Let 
* x[1..n] be decision variables
* c[1..m] be decision variables
* b[1..m+1] be scalar values

BIN_COUNTS(x,c,b) holds iff c[j] is equal to the count of values assigned to x[1..n] which lie within interval [b[j],b[j+1]).

A selection of BIN_COUNTS decompositions can be found in class [BincountsDecompositions](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/bincounts/BincountsDecompositions.java).
