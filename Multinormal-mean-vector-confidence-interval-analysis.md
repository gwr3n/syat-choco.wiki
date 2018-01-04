Consider the following dataset

<table>
<tr>
<th>Group 1</th><th>Group 2</th><th>Group 3</th>
</tr>
<tr><td>3.57329</td><td>9.83132</td><td>9.80335</td></tr>
<tr><td>6.5655</td><td>9.7379</td><td>8.79726</td></tr>
<tr><td>-2.06033</td><td>6.6339</td><td>13.6045</td></tr>
<tr><td>0.469477</td><td>8.20049</td><td>9.4932</td></tr>
<tr><td>3.05632</td><td>7.19737</td><td>8.50685</td></tr>
<tr><td>5.54063</td><td>9.19586</td><td>9.22433</td></tr>
</table>

We are interested in determining confidence intervals for group means and, possibly, test hypotheses investigating relations among these mean values, e.g. "mean of group 1 is different than mean fo group 2."

A classical way to accomplish this task is to use ANOVA. An ANOVA table for the above datase is shown below.

<table>
<tr><td>ANOVA</td></tr>
<tr><th></th><th>DF</th><th>SumOfSq</th><th>MeanSq</th><th>F-Ratio</th><th>p-value</th></tr>
<tr><td>Model</td><td>2</td><td>166.387</td><td>83.1935</td><td>16.0089</td><td>0.000189984</td></tr>
<tr><td>Error</td><td>15</td><td>77.9505</td><td>5.1967</td></tr>
<tr><td>Total</td><td>17</td><td>244.337</td></tr>
<tr><td>Means</td></tr>
<tr><td>Overall</td><td>7.07618</td></tr>
<tr><td>Group 1</td><td>2.85748</td></tr>
<tr><td>Group 2</td><td>8.46614</td></tr>
<tr><td>Group 3</td><td>9.90492</td></tr>
</table>

From which one may conclude - since the p-value is very small - that the null hypothesis "all means are equal" can be rejected.

A Declarative Statistics model for ANOVA can be found in class [ANOVA.java](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/anova/ANOVA.java). 

Testing specific hypotheses investigating relations among these mean values, e.g. "mean of group 1 is different than mean fo group 2," requires specific ad-hoc testing techniques (e.g. Tukey test) in ANOVA.

In Declarative Statistics, however, this analysis can be performed in a seamless way. Below we illustrate a Declarative Statistics model for comparing, as in ANOVA, means of different groups of observations.

![Declarative Statistics model to compare group means](https://gwr3n.github.io/syat-choco/img/hotelling.jpeg)

This model is implemented in class [Hotelling.java](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/hotelling/multinormal/Hotelling.java)

The set of all solutions to the model presented above is shown below; the three axes represent mean value for each group. This set of solution captures the confidence region for the group mean vector.

![Set of all solutions to the model model to compare group means](https://gwr3n.github.io/syat-choco/img/hotelling_solution_set.jpeg)

The code to obtain the set of all solutions is available in class [HotellingConfidenceRegion.java](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/hotelling/multinormal/HotellingConfidenceRegion.java). 

Assuming now we aim to test the ANOVA null hypothesis: "all group means are equal", we simply need to extend the model as shown below

![Declarative Statistics model to test the null hypothesis that all group means are equal](https://gwr3n.github.io/syat-choco/img/hotelling_restricted.jpeg)

that is, we post the additional constraints (3) below

    solver.post(new RealConstraint("mean equality ",
                                   "{0}={1}",
                                   Ibex.HC4_NEWTON, 
                                   new RealVar[]{muVariable[0],muVariable[1]}
                                  ));
      
    solver.post(new RealConstraint("mean equality ",
                                   "{0}={1}",
                                   Ibex.HC4_NEWTON, 
                                   new RealVar[]{muVariable[1],muVariable[2]}
                                  ));

The extended model does not admit a solution - i.e. the confidence region is empty - this is in line with our findings from the ANOVA table and analysis presented above.

Assuming instead we aim to test the hypothesis "mean of group 2 is equal to mean of group 3", we simply post the second of the two constraints above. The resulting restricted set of solutions is highlighted in the figure below.

![Restricted set of solutions to the model model to compare group means](https://gwr3n.github.io/syat-choco/img/hotelling_restricted_solution_set.jpeg)

Since the sestricted set of solutions is not empty, the hypothesis cannot be rejected at the prescribed significance level, i.e. 0.1.