Running a fit in general requires the following steps:

- Creating a `HQCDP` object. At this point you can pass several parameters that configure the run, like the `fixed` values among others.
- Calling the `fit` function with the previously created object, together with the initial conditions for the parameters that will be fitted. 

In what follows we describe some examples of fits, and how different options can be used.

# Custom `H(J)` function
We can define any function `H(J)` before creating the `HQCDP` object and pass it to its constructor. For example:
```r
library(HQCDP)
flog.threshold(DEBUG)
# you may want to sleep the execution until REDIS loads all
Sys.sleep(30)
init()

hparsInitDefault <- c(3.6988, -30.2817, 89.8098)
H2 <- function(J, hpars) exp(hpars[1] + hpars[2] * (J - 1) + hpars[3] * (J - 1)^2)

# create the HQCDP object and configure it
HQCDP(H = H2, hparsInitDefault = hparsInitDefault) %>%
addKernel %>%
addProcessObservable(DVCSDSigma()) %>%
addProcessObservable(DVCSSigma()) -> p
fit(p, pars = c(invls = 6.774452, a = -4.924121, b = 1.694529, c = 0.678906, d = -0.253638),
         zstar = 0.491825,
         hpars = c(2.662843, -29.324414, 90.975933),
         method = 'BFGS')
# show the warnings, if any
warnings()
```

Notice how `H2` function is passed as definition of `H` and how the numbers of `hpars` matches the arity of the `H2` function.