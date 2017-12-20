Welcome to the syat-choco wiki!

## Prerequisites

The library is based on [Choco 3.3.3](http://www.choco-solver.org/) and [Ibex 2.3.1](http://www.ibex-lib.org) please refer to the respective websites for installation instructions.

## Structure of the library

The library comprises the following packages

- `org.chocosolver.solver.constraints.nary`
- `org.chocosolver.solver.constraints.statistical`

The first package, `org.chocosolver.solver.constraints.nary`, comprises decompositions of the following global constraints: bincounts, contingency, deviation, matrix, and mean (see Rossi et al., "<a href="http://arxiv.org/abs/1708.01829">Declarative Statistics<a/>", 2017).

It also features a comprehensive set of examples in package

- `org.chocosolver.samples.statistical`
