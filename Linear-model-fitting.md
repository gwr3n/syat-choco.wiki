In linear model fitting we consider a set of random variates `v[t]` for `t=1,...,T` generated according to

    v[t] = a*t+b+e[t]

our aim is to characterise parameters a and b given a random error e[t]. In what follow we shall assume the random error is normal with mean zero and known or unknown standard deviation.

Relevant questions that can be asked about parameters a and b are
* what are the most likely values for these parameters?
* what are their confidence intervals?

The declarative statistics model for this problem is the following

![Declarative Statistics model for linear model fitting](https://gwr3n.github.io/syat-choco/img/linear_model_fitting.jpeg)

We consider an example with the following random variates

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