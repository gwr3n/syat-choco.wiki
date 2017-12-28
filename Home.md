Welcome to the syat-choco wiki!

**syāt** is a suite of declarative modelling tools for statistical analysis.

![Declarative Statistics](https://gwr3n.github.io/syat-choco/img/syat-choco-small.png)

Global constraints and modeling tools covered in this wiki have been originally introduced in R. Rossi et al., [Declarative Statistics](http://arxiv.org/abs/1708.01829), 2017.

## Prerequisites

The library is based on [Choco 3.3.3](http://www.choco-solver.org/) and [Ibex 2.3.1](http://www.ibex-lib.org) please refer to the respective websites for installation instructions.

## Structure of the library

The library comprises the following packages

- `org.chocosolver.solver.constraints.nary`
- `org.chocosolver.solver.constraints.statistical`

The first package, `org.chocosolver.solver.constraints.nary`, comprises decompositions of the following global constraints: 
[bincounts](BIN_COUNTS),
[contingency](CONTINGENCY),
[matrix](MATRIX),
[mean](MEAN),
standard deviation,
pooled standard deviation,
standard error,
variance, and
pooled variance
(see Rossi et al., "<a href="http://arxiv.org/abs/1708.01829">Declarative Statistics<a/>", 2017).

The second package, `org.chocosolver.solver.constraints.statistical`, building upon the previous global constraints, features decompositions of the following statistical constraints: [Student _t_](Student-t-test), chi-square, Kolmogorov-Smirnov, Fisher Ratio, and Hotelling _t_-square (see Rossi et al., "<a href="http://arxiv.org/abs/1708.01829">Declarative Statistics<a/>", 2017).

A comprehensive set of examples is provided in package

- `org.chocosolver.samples.statistical`