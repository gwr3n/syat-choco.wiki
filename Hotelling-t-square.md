Hotelling’s T square distribution is a multivariate generalisation of the chi square distribution. Hotelling’s t square statistic is used in multivariate hypothesis testing to assess differences between mean vectors of different samples.

Let
* <x[1],...,x[p]>[1..n] be a list of n p-dimensional tuples of decision variables
* Sigma[1..p][1..p] be a matrix of decision variables
* Sigma^{-1}[1..p][1..p] be a matrix of decision variables
* m[1..p] be a list of decision variables

tStatistic(<x[1],...,x[p]>,Sigma,m,t) holds iff s=n(s-m)'Sigma^{-1}(s-m) where MEAN(x[i],s[i]) for all i=1,...,p; and MATRIX_INVERSION(S,Sigma^{-1})

If the variance-covariance matrix S must be estimated from the data

tStatistic(<x[1],...,x[p]>,m,t) holds iff s=n(s-m)'S^{-1}(s-m) where MEAN(x[i],s[i]) for all i=1,...,p; COVARIANCE(x[i],x[j],S[i][j]) for all i,j=1,...,p; and MATRIX_INVERSION(S,Sigma^{-1})

Class [tStatistic](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/statistical/t/tStatistic.java) implements decompositions of tStatistic.

Class [tSquareStatisticTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/statistical/hotelling/tSquareStatisticTest.java) provides a test suite.
