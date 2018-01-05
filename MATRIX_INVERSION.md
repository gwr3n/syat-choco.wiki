Let
* A and B be two matrices

MATRIX(A,B) holds iff AB=I, i.e. if B is the inverse of A.

Class [GaussJordan](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/nary/matrix/GaussJordan.java) implements a MATRIX decomposition based on [Gauss-Jordan elimination](https://en.wikipedia.org/wiki/Gaussian_elimination).

Class [GaussJordanTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/nary/matrix/GaussJordanTest.java) provides a test suite.