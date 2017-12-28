The Chi square statistical constraint captures [Pearson’s chi square statistic](https://en.wikipedia.org/wiki/Pearson%27s_chi-squared_test#Calculating_the_test-statistic), which can be employed, for instance, to carry out a [goodness of fit test](https://en.wikipedia.org/wiki/Goodness_of_fit#Pearson's_chi-squared_test) to establish whether an observed frequency distribution differs from a theoretical distribution.

Let 
* x[1..n] be decision variables representing random variates
* c[1..m] be a decision variables representing bin counts
* t[1..m] be a decision variable representing teoretical reference counts
* b[1..m+1] be scalar values
* s be chi square statistic

chi_square(x,t,b,s) holds iff BIN_COUNTS(x,c,b) and s=(c[1]-t[1])^2/t[1]+...+(c[m]-t[m])^2/t[m]

Furthermore, let
* <x,y>[1..n] be paired decision variables representing paired random variates
* b[1..q+1] be scalar values
* d[1..p+1] be scalar values

chi_square_independence(<x,y>,s) holds iff CONTINGENCY(<x,y>,c,h,w) and s=sum_{i,j}(c[i,j]-E[i,j])^2/E[i,j], where E[i,j]=h[i]w[j]/n.

Package [chisquare](https://github.com/gwr3n/syat-choco/tree/master/src/main/java/org/chocosolver/solver/constraints/statistical/chisquare) implements decompositions for the above constraints.

Package [chisquare](https://github.com/gwr3n/syat-choco/tree/master/src/test/java/org/chocosolver/solver/constraints/statistical/chisquare) provides a test suite.
