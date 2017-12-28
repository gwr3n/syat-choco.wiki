The one-sample [Kolmogorov-Smirnov](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test) (KS) test is a non-parametric test used to compare a sample with a reference CDF defined on a continuous support under the null hypothesis that the sample is drawn from such reference distribution.


The [two-sample KS test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test#Two-sample_Kolmogorov%E2%80%93Smirnov_test) compares two sets of random variates, not necessarily of equal size, under the null hypothesis that the respective samples are drawn from the same distribution.

Package [kolmogorovsmirnov](https://github.com/gwr3n/syat-choco/tree/master/src/main/java/org/chocosolver/solver/constraints/statistical/kolmogorovsmirnov) contains classes implementing the KS statistical constraint and associated propagators. This constraint should ideally be accessed via the factory class [IntConstraintFactorySt](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/IntConstraintFactorySt.java).

Class [KolmogorovSmirnovTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/statistical/kolmogorovsmirnov/KolmogorovSmirnovTest.java) implements a test suite.