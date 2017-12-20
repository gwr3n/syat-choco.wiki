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

Consider the classical statistical problem in which we are given a set of observations

    int[] data = {8, 14, 6, 12, 12, 9, 10, 9, 10, 5};

for instance repeated measurements of the weight of an object subject to measurement errors - and our aim is to compute the confidence interval for the object weight.

For further information on the theory underpinning the computation of this confidence interval please refer to the following Wikipedia page on [Confidence Interval](https://en.wikipedia.org/wiki/Confidence_interval#Theoretical_example).

An excerpt of the relevant code is given below.

    double precision = 1.e-4;  // Set precision for real constraints, required by Ibex
    double alpha = 0.1;        // Set significance level (note that 1-significance=confidence level)

    /**
     * Define decision variables representing observed realisations
     */
    int populationSize = data.length;
    IntVar[] population = new IntVar[populationSize];
    for(int i = 0; i < populationSize; i++)
      population[i] = VariableFactory.bounded("sample "+i, data[i], data[i], solver); 
    
    /**
     * Define decision variable representing mean values that are compatible (at prescribed confidence level) with realisations
     */
    public IntVar mean = VariableFactory.bounded("mean", 0, 20, solver); 
    
    /**
     * RealVar representing feasible values of Student's t statistics at prescribed confidence level
     */    
    StudentDist tDist = new StudentDist(populationSize - 1);    
    RealVar t = VariableFactory.real("tStatistic", tDist.inverseF(alpha/2), tDist.inverseF(1-alpha/2), precision, solver); 
    
    /**
     * Student's t statistical constraint
     */
    tStatistic.decompose("tStatistic_cons", population, VariableFactory.real(mean, precision), t, precision);  

If we compute all solutions to this problem we find that feasible values of `mean` are `8, 9, 10, 11`. This is in line with standard results that can be obtained from off-the-shelf statistical packages.

NOTE: To run this example one must call java with the option `-Djava.library.path=[...]/path/to/Ibex/lib`, moreover Ibex must be correctly compiled and installed in folder `/path/to/Ibex/lib`. For further information please refer to [Choco 3.3.3](http://www.choco-solver.org/) and [Ibex 2.3.1](http://www.ibex-lib.org).