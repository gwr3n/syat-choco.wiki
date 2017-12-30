Let 
* x[1..n] be decision variables
* m be a decision variable
* t be a decision variable

t_statistic(x,m,t) holds iff t is equal to the t statistic associated with the null hypothesis 'the mean of the random variable that generated x[1..n] is m'.

Furthermore, let
* y[1..n] be decision variables

t_statistic(x,y,t) holds iff t is equal to the t statistic associated with the null hypothesis 'the random variables that generated x[1..n] and y[1..n] feature the same mean'.

Class [tStatistic](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/solver/constraints/statistical/t/tStatistic.java) implements decompositions for the above constraints.

Class [tStatisticTest](https://github.com/gwr3n/syat-choco/blob/master/src/test/java/org/chocosolver/solver/constraints/statistical/t/tStatisticTest.java) provides a test suite.

## One-sample Student's _t_ test

The complete code of this example is available in class [`TTest`](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/ttest/TTest.java).

Consider the classical statistical problem in which we are given a set of observations
     
    /**
    * Input data. These have been generated from a Poisson with mean 10.
    */
    int[] data = {8, 14, 6, 12, 12, 9, 10, 9, 10, 5};

for instance repeated measurements of the weight of an object subject to measurement errors - and our aim is to compute the confidence interval for the object weight.

For further information on the theory underpinning the computation of this confidence interval please refer to the following Wikipedia page on [Confidence Interval](https://en.wikipedia.org/wiki/Confidence_interval#Theoretical_example).

An excerpt of the relevant code is given below.

    /**
     * Set precision for real constraints, required by Ibex
     */
    double precision = 1.e-4;  

    /**
     * Set significance level (note that 1-significance=confidence level)
     */
    double alpha = 0.1;        

     /**
      * Define decision variables representing observed realisations
      */
     population = IntStream.iterate(0, i -> i + 1)
                           .limit(data.length)
                           .mapToObj(i -> VariableFactory.bounded("sample "+i, 
                                                                  data[i], 
                                                                  data[i], 
                                                                  solver))
                           .toArray(IntVar[]::new);
    
    /**
     * Define decision variable representing mean values that 
     * are compatible (at prescribed confidence level) with realisations
     */
    public IntVar mean = VariableFactory.bounded("mean", 0, 20, solver); 
    
    /**
     * RealVar representing feasible values of Student's t 
     * statistics at prescribed confidence level
     */    
    StudentDist tDist = new StudentDist(data.length - 1);    
    RealVar t = VariableFactory.real("tStatistic", 
                                     tDist.inverseF(alpha/2), 
                                     tDist.inverseF(1-alpha/2), 
                                     precision, 
                                     solver); 
    
    /**
     * Student's t statistical constraint
     */
    tStatistic.decompose("tStatistic_cons", 
                         population, 
                         VariableFactory.real(mean, precision), 
                         t, 
                         precision);  

If we compute all solutions to this problem we find that feasible values of `mean` are `8, 9, 10, 11`. This is in line with standard results that can be obtained from off-the-shelf statistical packages.

NOTE: To run this example one must call java with the option `-Djava.library.path=[...]/path/to/Ibex/lib`, moreover Ibex must be correctly compiled and installed in folder `/path/to/Ibex/lib`. For further information please refer to [Choco 3.3.3](http://www.choco-solver.org/) and [Ibex 2.3.4](http://www.ibex-lib.org) or to our quick [Ibex installation notes](Ibex-quick-installation-notes) is you run MacOS.

## Independent two-sample Student's _t_ test

The complete code of this example is available in class [`TwoSampleTTest`](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/ttest/TwoSampleTTest.java).

Consider two independent and identically distributed samples obtained from two populations. The independent samples t-test statistical constraint is used to determine if these two samples originate from populations that are significantly different from each other. This test is used only when it can be assumed that the two distributions have the same variance. 

    /**
     * Input data
     */
    int[] dataX = {9, 3, 7, 8, 8, 5, 8, 5, 3, 6};        //Poisson with rate 7
    int[] dataY = {9, 10, 9, 6, 11, 8, 10, 11, 14, 11};  //Poisson with rate 10

    /**
     * Define decision variables representing observed realisations
     */
    populationX = IntStream.iterate(0, i -> i + 1)
                           .limit(dataX.length)
                           .mapToObj(i -> VariableFactory.bounded("sample X "+i, 
                                                                  dataX[i], 
                                                                  dataX[i], 
                                                                  solver))
                           .toArray(IntVar[]::new);
        
    populationY = IntStream.iterate(0, i -> i + 1)
                           .limit(dataY.length)
                           .mapToObj(i -> VariableFactory.bounded("sample Y "+i, 
                                                                  dataY[i], 
                                                                  dataY[i], 
                                                                  solver))
                           .toArray(IntVar[]::new);
        
    /**
     * RealVar representing feasible values of Student's t 
     * statistics at prescribed confidence level
     */ 
    StudentDist tDist = new StudentDist(dataX.length + dataY.length - 2);
    RealVar t = VariableFactory.real("tStatistic", 
                                     tDist.inverseF(alpha/2), 
                                     tDist.inverseF(1-alpha/2), 
                                     precision, 
                                     solver);
        
    /**
     * Student's t statistical constraint
     */
    tStatistic.decompose("tStatistic_cons", 
                         populationX, 
                         populationY, 
                         t, 
                         precision);

This problem does not admit any feasible assignment, since the samples have been obtained from different populations: two Poisson stochastic processes with rates 7 and 10, respectively.