A type of stochastic process known as $It\hat{o}$ process is a generalized Weiner process which can be written algebraically as
<p align="center"> $$dx = a(x,t)dt + b(x,t)dz$$</p>

The $b(x,t)dz$ term can be thought of as adding noise or variability to the path followed by $x$ (over time $t$).

The discrete version of this equation is given by
<p align="center"> $$\Delta x = a(x,t)\Delta t + b(x,t)\epsilon\sqrt\Delta t$$</p>

where $\epsilon$ is a random normal variable with mean $0$ and standard deviation $1$.

When modelling the stochastic process for stock prices, it is observed that the expected percentage return required by investors from a stock is independent of the stock's price. This means that in a short interval of time, $\Delta t$, the expected increase in stock price S is $\Delta S = \mu S\Delta t$ for some constant parameter $\mu$.

In practice, a stock price also exhibits volatility. A reasonable assumption is that the variability of the percentage return in a short period of time, is the same regardless of the stock price.

Putting these facts together, the stochastic model for stock prices has the algebraic form
<p align="center"> $$ dS = \mu Sdt + \sigma Sdz$$ </p>
or
<p align="center"> $$ \frac{dS}{S} = \mu dt + \sigma dz$$ </p>

This model of stock-price behaviour is called Geometric Brownian motion.

The discrete version of this model has the equation
<p align="center"> $$ \Delta S = \mu S\Delta t + \sigma S\epsilon\Delta t$$ </p>

The variable $\mu$ is the *expected rate of return* of the stock price. The variable $\sigma$ is its *volatility*. If we know $\mu, \sigma$, we can run a Monte Carlo simulation by starting with some stock price $S_0$ and sampling $\epsilon$ at random repeatedly to get $S_0 + \Delta S, S_0 + 2\Delta S,S_0 + 3\Delta S, ... $.

# Log returns
Let $S_i$ denote the price of a security on day $i$. In our case, these are prices of stock indices.

In the stochastic process defined above, the daily log return 

$$ u_i = \ln\left(\frac{S_i}{S_{i-1}}\right) $$

is normally distributed, by $It\hat{o}'s$ lemma. The mean of this distribution is the *drift* of the security, while the standard deviation is the *volatility*.

Log returns are very convenient because they sum in a nice manner. Since

$$\begin{align*}
\sum_{i=1}^n u_i &= \ln\left(\frac{S_n}{S_{n-1}}\right) + \dots + \ln\left(\frac{S_1}{S_0}\right) \\
&= \ln(S_n) - \ln(S_{n-1}) + \ln(S_{n-1}) - \ln(S_{n-2}) + \dots + \ln(S_1) - \ln(S_0) \\
&= \ln(S_n) - \ln(S_0) \\
&= \ln\left(\frac{S_n}{S_0}\right) 
\end{align*}$$

we get that

$$ S_n = S_0 \exp{\sum_{i=1}^n u_i}. $$

The drift of the security is equal to $\mu-\frac{1}{2}\sigma^2$.

Thus, we have the mean (or expected values) as
<p align="center"> $$\mathbb{E}\left(\frac{\Delta S}{S}\right) = \mu$$ </p>
<p align="center"> $$\mathbb{E}(\Delta(\ln S)) = \mu-\frac{1}{2}\sigma^2$$ </p>

# Assumptions to simplify calculations
We use historical data to estimate $\mu$ and $\sigma$ of stock indices and then run Monte Carlo simulations. We make use of the following observations.

- We do not need the volatility for the entire historical data.
- We only need the volatility of the stock prices on the current day.
- Volatility estimation can be done in a number of ways (eg: EWMA, ARCH, GARCH) which are interesting on their own. In particular, we have implemented GARCH(1,1) on a related project [here](https://github.com/GautamGopalKrishnan/garch) on github.
- We instead do a rolling volatility calculation on the previous $n$ days.
- This makes it a maximum likelihood estimate instead of an unbiased estimate but it simplifies calculations.
- The expected change in a variable is very small when compared with the standard deviation of changes.
- So, we assume that the mean of the daily log return over the previous $n$ days is 0.
- We check that $\mu$ has remained roughly constant over time and we use the mean from historical data for $\mu$.

With these simplifications, we get $\mu$, $\sigma$ and run $N$ Monte Carlo simulations for a large value of $N$ to predict the prices of selected stock indices in the near future.