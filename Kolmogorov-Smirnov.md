The one-sample [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) (KS) test is a non-parametric test used to compare a sample with a reference CDF defined on a continuous support under the null hypothesis that the sample is drawn from such reference distribution.

Let 
* x[1..n] be decision variables representing random variates
* d be target [Distribution](https://www.iro.umontreal.ca/~simul/ssj-2/doc/html/umontreal/iro/lecuyer/probdist/Distribution.html) or a [parameterised distribution](https://github.com/gwr3n/syat-choco/tree/master/src/main/java/org/chocosolver/solver/constraints/statistical/kolmogorovsmirnov/distributions) - note that the current implementation only supports distributions parameterised by a single parameter
* op be an arithmetical operator ("=","!=","<" etc; see `org.chocosolver.solver.constraints.Operator`)
* 𝛼 be the confidence level

kolmogorov_smirnov(x,d,op,𝛼) implements the relevant (two-tailed, single-tailed etc) one-sample KS test according to the arithmetical operator provided.

The [two-sample KS test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test#Two-sample_Kolmogorov%E2%80%93Smirnov_test) compares two sets of random variates, not necessarily of equal size, under the null hypothesis that the respective samples are drawn from the same distribution.

Let
* y[1..m] be decision variables representing random variates

kolmogorov_smirnov(x,y,op,𝛼) implements the relevant (two-tailed, single-tailed etc) two-sample KS test according to the arithmetical operator provided.

Package [kolmogorovsmirnov](https://github.com/gwr3n/syat-choco/tree/master/src/main/java/org/chocosolver/solver/constraints/statistical/kolmogorovsmirnov) contains classes implementing the KS statistical constraint and associated propagators. This constraint should ideally be accessed via the factory class [SyatConstraintFactory](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/SyatConstraintFactory.java).

Class [KolmogorovSmirnovTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/statistical/kolmogorovsmirnov/KolmogorovSmirnovTest.java) implements a test suite.