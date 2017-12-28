This constraint captures a [contingency table](https://en.wikipedia.org/wiki/Contingency_table).

Let 
* b[1..q+1] be scalar values
* d[1..p+1] be scalar values
* <x,y>[1..n] be pairs of decision variables 
* c[1..q;1..p] be decision variables
* h[1..q] be decision variables
* w[1..p] be decision variables

CONTINGENCY(b,d,<x,y>,c,h,w) holds iff c[i,j] is equal to the number of occurrences in <x,y>[1..n] such that x belongs to [b[i],b[i+1]) and y belongs to [d[i],d[i+1]); h[i]=c[i,1]+...+c[i,p] for i=1,...,q; w[j]=c[1,j]+...+c[q,j] for j=1,...,p.

Class [ContingencyDecompositions](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/contingency/ContingencyDecompositions.java) offers a selection of integer and real valued BIN_COUNTS decompositions.

Class [ContingencyDecompositionsTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/contingency/ContingencyDecompositionsTest.java) provides a test suite.