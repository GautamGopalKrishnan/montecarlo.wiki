# Mathematics behind Monte Carlo Simulations

Let $X$ be a random variable with mean $\mu$ and standard deviation $\sigma$. If $X_1, X_2,...,X_N$ are independent random variables with distributions identical to $X$, then by the law of large numbers, their average will converge to $\mu$.

By the central limit theorem, the distribution of the sum of $X_1,X_2,...,X_N$ will be approximately normal, and by the rule of "three sigmas", we have

<h3 align="center"> $\mathbb{P}(|\frac{1}{N}\sum X_i - \mu|<\frac{3\sigma}{\sqrt N}) \sim 0.997$</h3>

i.e. the probability that the average value of these random variables is approximately $\mu$ with an error of at most $\frac{3\sigma}{\sqrt N}$ is about 99.7%.

If we want to estimate some unknown quantity $\mu$, we can find $N$ values of some random variable $X$ by repeated (and independent) sampling and calculate it's average to get an estimate. The larger the value of $N$, the better the estimate.

# Estimating mathematical constants

To estimate mathematical constants, we need to devise random variables whose expected value is the quantity we want to estimate. By fixing a large value of $N$ (say $10^7$), we repeatedly sample and then take the average of the outcomes.

- ## Method 1 to estimate $\pi$
The area of the largest circle that can be drawn in a unit square is $\pi(\frac{1}{2})^2 = \frac{\pi}{4}$ because the circle will have radius $\frac{1}{2}$. If we pick a point in the unit square at random, then the probability that it lies within the circle is $\frac{\pi}{4}$. The indicator function to check if a point chosen in the square at random is within the circle is our random variable. 

Picking $N$ points and calculating the average number of points in the circle is an estimate of $\frac{\pi}{4}$. We multiply our estimate by $4$ to get an estimate of $\pi$.

- ## Method 2 to estimate $\pi$ (using Buffon's needle problem)
Let's say we have a graph sheet with horizontal and vertical lines that are spaced 1 unit apart. If we randomly drop a needle with length $\frac{1}{2}$ on the graph sheet, then the probability that it crosses a horizontal line on the graph sheet is $\frac{1}{\pi}$. 

The indicator function to check if the needle crosses a horizontal line is our random variable with expected value $\frac{1}{\pi}$.

Picking $N$ random instances of needle drops on a graph sheet and counting the average number of horizontal line crossings gives us an estimate of $\frac{1}{\pi}$. We take its reciprocal to get an estimate of $\pi$. 

Note: We could do the same for vertical line crossings and the result is the same. We could change the needle length and still get an estimate. If the needle length is $2l$, then the expected value is $\frac{4l}{\pi}$. 

This was a question first posed in the 18th century and it is called Buffon's needle problem.

- ## Method to estimate Euler's number $e$

We uniformly randomly draw numbers from the interval $(0,1)$ until the sum exceeds $1$. Then the number of such numbers needed has an expected value of $e$ (which is Euler's number).

One way to see this is the fact that the probability of the sum of the first $n$ numbers chosen being less than $1$ is $\frac{1}{n!}$. Then the expected number of number we need is the sum of all these probabilities as we vary $n$, which gives us $e$.

We run $N$ simulations where we constantly pick numbers at random from $(0,1)$ interval until the sum exceeds $1$. The average number of numbers needed gives us an estimate of $e$.

- ## Method to estimate Euler's constant $\gamma$



# Estimating prices of stock indices
