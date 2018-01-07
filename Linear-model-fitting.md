In linear model fitting we consider a set of random variates `v[t]` for `t=1,...,T` generated according to

    v[t] = a*t+b+e[t]

our aim is to characterise parameters a and b given a random error e[t]. In what follow we shall assume the random error is normal with mean zero and known or unknown standard deviation.

Relevant questions that can be asked about parameters a and b are
* what are the most likely values for these parameters?
* what are their confidence intervals?

The declarative statistics model for this problem is the following

![Declarative Statistics model for linear model fitting](https://gwr3n.github.io/syat-choco/img/linear_model_fitting.jpeg)

The model exploits a chi square goodness of fit statistical constraint to fit normally distributed errors.

We consider an example with the following random variates

    t	 v[t]
    1	 −2.1194
    2	 5.2908
    3	 3.3477
    4	 −1.5244
    5	 −2.1176
    6	 −3.1393
    7	 0.0315
    8	 4.4921
    9	 12.0756
    10	 −5.7345
    11	 4.8176
    12	 −0.3873
    13	 −0.2451
    14	 5.4764
    15	 13.5136
    16	 7.8243
    17	 9.2796
    18	 11.6402
    19	 16.7245
    20	 9.7440

The most likely values of the parameters, obtained with the model in class [LinearModelFitNormal](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/modelfit/linear/normal/LinearModelFitNormal.java) are shown below.

![Linear model fitting most likely parameters](https://gwr3n.github.io/syat-choco/img/linear_model_fitting_most_likely.jpeg)

The dots represent random variates; the solid line is the model that generated these variates, which we are trying to estimate. The dotted line, is the model obtained via the method of least squares. The dashed line is the model obtained via declarative statistics.

Confidence intervals for the parameters, obtained via the model in class [LinearModelFitNormalCI](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/modelfit/linear/normal/LinearModelFitNormalCI.java), are shown below.

    Parameter
    a (-0.27,1.56)
    b (-13.4,7.98)
    σ (2.82,16.8)

A slice of the associated confidence region (for σ fixed to 5) is shown below.

![Linear model fitting confidence region for a and b](https://gwr3n.github.io/syat-choco/img/linear_model_fitting_confidence_region.jpeg).

Class [LinearModelFitNormalCIBatch](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/modelfit/linear/normal/LinearModelFitNormalCIBatch.java) can be used to validate nominal coverage probability.

A further example involving Poisson distributed errors in provided in class [TwoLinearModelsFitPoisson](https://github.com/gwr3n/syat-choco/blob/master/src/main/java/org/chocosolver/samples/statistical/modelfit/linear/poisson/TwoLinearModelsFitPoisson.java).