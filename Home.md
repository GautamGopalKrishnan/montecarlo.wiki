# Mathematics behind Monte Carlo simulations

Let $X$ be a random variable with mean $\mu$ and standard deviation $\sigma$. 

If $X_1, X_2,...,X_N$ are independent random variables with distributions identical to $X$, then by the law of large numbers, their average will converge to $\mu$.

By the central limit theorem, the distribution of the sum of $X_1,X_2,...,X_N$ will be approximately normal, and by the rule of "three sigmas", we have

<p align="center"> $\mathbb{P}(|\frac{1}{N}\sum X_i - \mu|<\frac{3\sigma}{\sqrt N}) \sim 0.997$</p>

i.e. the probability that the average value of these random variables is approximately $\mu$ with an error of at most $\frac{3\sigma}{\sqrt N}$ is about 99.7%.

If we want to estimate some unknown quantity $\mu$, we can find $N$ values of some random variable $X$ by repeated (and independent) sampling and calculate its average to get an estimate. 

The larger the value of $N$, the better the estimate.

# References
1. Options, futures and other derivatives by John C Hull
2. Fifty challenging problems in probability with solutions by Frederick Mosteller
3. A primer for the Monte Carlo Method by Ilya M. Sobol'