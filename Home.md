Welcome to the syat-choco wiki!

## Prerequisites

The library is based on [Choco 3.3.3](http://www.choco-solver.org/) and [Ibex 2.3.1](http://www.ibex-lib.org) please refer to the respective websites for installation instructions.

## Structure of the library

The library comprises the following packages

- `org.chocosolver.solver.constraints.nary`
- `org.chocosolver.solver.constraints.statistical`

The first package, `org.chocosolver.solver.constraints.nary`, comprises decompositions of the following global constraints: bincounts, contingency, deviation, matrix, and mean (see Rossi et al., "<a href="http://arxiv.org/abs/1708.01829">Declarative Statistics<a/>", 2017).

The second package, building upon the previous global constraints, features decompositions of the following statistical constraints: chi-square, Kolmogorov-Smirnov, Fisher Ratio, Student _t_, Hotelling _t_-square (see Rossi et al., "<a href="http://arxiv.org/abs/1708.01829">Declarative Statistics<a/>", 2017).

A comprehensive set of examples is provided in package

- `org.chocosolver.samples.statistical`

## Student's _t_ test in Declarative Statistics

The complete code of this example is available in class [`TTest`](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/ttest/TTest.java).

