Let 
* x[1..n] be decision variables
* c[1..m] be decision variables
* b[1..m+1] be scalar values

BIN_COUNTS(x,c,b) holds iff c[j] is equal to the count of values assigned to x[1..n] which lie within interval [b[j],b[j+1]).

Class [BincountsDecompositions](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/bincounts/BincountsDecompositions.java) offers a selection of integer and real valued BIN_COUNTS decompositions.

## Example

* Domain of x[1]: {3,4}
* Domain of x[2]: {1,2,4}
* Domain of x[3]: {2,3,4}

* Domain of c[1]: {1,3}
* Domain of c[2]: {0,1}

* Bin boundaries b: {1,3,5}

After filtering BIN_COUNTS(x,c,b)

* Domain of x[1]: {3,4}
* Domain of x[2]: {1,2}
* Domain of x[3]: {2}

* Domain of c[1]: {2}
* Domain of c[2]: {1}

The code of this example is available in class [BincountsTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/bincounts/BincountsTest.java) 