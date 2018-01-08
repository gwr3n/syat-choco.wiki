Welcome to the syat-choco wiki!

**syāt** is a suite of declarative modelling tools for statistical analysis.

![Declarative Statistics](https://gwr3n.github.io/syat-choco/img/multinormal.jpeg)

Global constraints and modeling tools covered in this wiki have been originally introduced in  Rossi et al., "[Declarative Statistics](http://arxiv.org/abs/1708.01829)", 2017.

## Prerequisites

The library is based on [Choco 3.3.3](http://www.choco-solver.org/) and [Ibex 2.3.4](http://www.ibex-lib.org) please refer to the respective websites for installation instructions.

Alternatively, see our quick [Ibex installation notes](Ibex-quick-installation-notes) for MacOS.

## Structure of the library

The library ([javadoc](https://gwr3n.github.io/syat-choco/javadoc)) comprises the following packages

- `org.chocosolver.solver.constraints.nary`
- `org.chocosolver.solver.constraints.statistical`

The first package, `org.chocosolver.solver.constraints.nary`, comprises decompositions of the following global constraints: 
[bincounts](BIN_COUNTS),
[contingency](CONTINGENCY),
[matrix inversion](MATRIX_INVERSION),
[dot product](DOT_PRODUCT), 
[mean](MEAN),
[variance](VARIANCE),
[standard deviation](STANDARD_DEVIATION),
[standard error](STANDARD_ERROR),
[pooled variance & pooled standard deviation](POOLED_VARIANCE_STANDARD_DEVIATION),
and [covariance](COVARIANCE).

The second package, `org.chocosolver.solver.constraints.statistical`, building upon the previous global constraints, features decompositions of the following statistical constraints: [Student t](Student-t-test), [chi square](Chi-square-statistic), [Kolmogorov-Smirnov](Kolmogorov-Smirnov), [Fisher Ratio](Fisher-Ratio), and [Hotelling t square](Hotelling-t-square).

A comprehensive set of examples is provided in package

- `org.chocosolver.samples.statistical`