To estimate mathematical constants, we need to devise random variables whose expected value is the quantity we want to estimate. By fixing a large value of $N$ (say $10^7$), we repeatedly sample and then take the average of the outcomes.

# Method 1 to estimate $\pi$
The area of the largest circle that can be drawn in a unit square is $\pi(\frac{1}{2})^2 = \frac{\pi}{4}$ because the circle will have radius $\frac{1}{2}$. If we pick a point in the unit square at random, then the probability that it lies within the circle is $\frac{\pi}{4}$. The indicator function to check if a point chosen in the square at random is within the circle is our random variable. 

Picking $N$ points and calculating the average number of points in the circle is an estimate of $\frac{\pi}{4}$. We multiply our estimate by $4$ to get an estimate of $\pi$.

# Method 2 to estimate $\pi$ (using Buffon's needle problem)
Let's say we have a graph sheet with horizontal and vertical lines that are spaced 1 unit apart. If we drop a needle with length $\frac{1}{2}$ on the graph sheet at random, then the probability that it crosses a horizontal line on the graph sheet is $\frac{1}{\pi}$. 

The indicator function to check if the needle crosses a horizontal line is our random variable with expected value $\frac{1}{\pi}$.

Picking $N$ random instances of needle drops on a graph sheet and counting the average number of horizontal line crossings gives us an estimate of $\frac{1}{\pi}$. We take its reciprocal to get an estimate of $\pi$. 

Note: We could do the same for vertical line crossings and the result is the same. We could change the needle length and still get an estimate. If the needle length is $2l$, then the expected value is $\frac{4l}{\pi}$. 

This was a question first posed in the 18th century and it is called Buffon's needle problem.

# Method to estimate Euler's number $e$

We uniformly draw numbers at random from the interval $(0,1)$ until the sum exceeds $1$. Then the number of such numbers needed has an expected value of $e$ (which is Euler's number).

One way to see this is the fact that the probability of the sum of the first $n$ numbers chosen being less than $1$ is $\frac{1}{n!}$. Then the expected number of number we need is the sum of all these probabilities as we vary $n$, which gives us $e$.

We run $N$ simulations where we constantly pick numbers at random from $(0,1)$ interval until the sum exceeds $1$. The average number of numbers needed gives us an estimate of $e$.

# Method to estimate Euler's constant $\gamma$
An interesting constant that shows up in different areas of mathematics is Euler's constant $\gamma$ (not to be confused with Euler's number $e$). One instance where it shows up in probability theory, is in estimating Harmonic series of the form 

<p align="center">$$1 + \frac{1}{2} + \frac{1}{3} + ... + \frac{1}{n}$$ </p>

An estimate of such a Harmonic series for large values of $n$ is 

<p align="center"> $$\ln(n) + \gamma + \frac{1}{2n}$$ </p> 

Another instance where $\gamma$ shows up is in a probability distribution called Gumbel distribution which we will use to estimate $\gamma$.

The Gumbel distribution with parameters $\mu$ and $\beta$ is a distribution with cumulative distribution function given by
<p align="center"> $$F(x) = exp(-exp(-\frac{(x-\mu)}{\beta}))$$ </p>

The Gumbel distribution has mean $\mu + \gamma\beta$ and variance $\frac{\pi^2}{6}\beta^2$ where $\gamma$ is Euler's constant.

The quantile function (inverse cumulative distribution function) $Q(p)$ of a Gumbel distribution is given by
$$Q(p) = \mu - \beta\ln(-\ln(p))$$.

If $U$ is drawn uniformly at random from $(0,1)$, then $Q(U)$ has a Gumbel distribution with parameters $\mu$ and $\beta$.

If we set $\mu$ and $\beta$ to be $0$ and calculate the average values of $Q(U)$ that we get, then we expect to get $\gamma$.

# Method to Geometrically estimate $\sqrt2$
If we uniformly pick a point at random on the x-axis between $0$ and $2$, then the probability that its distance from the origin is less than $\sqrt2$ (which amounts to checking if its square is less than $2$) is 

<p align="center"> $$\frac{\sqrt2}{2} = \frac{1}{\sqrt2}$$ </p>

In this manner, we don't explicitly use $\sqrt2$ in the condition we check (i.e $x^2 \leq 2 $). 

We pick $N$ points uniformly at random and take its average to get an estimate of $\sqrt2$. Its reciprocal is the desired estimate of $\sqrt2$.

# Method to estimate the golden ratio ($\phi$)
The golden ratio is a mathematical constant that appears in various contexts and has been studied since antiquity. It is the positive root of the quadratic equation $x^2 - x - 1 = 0$ and is equal to $\frac{1+\sqrt5}{2}$.

For $a$, $b$ with $a>b>0$, we say $a$ is in golden ratio to $b$ if
<p align="center"> $$\frac{a+b}{a} = \frac{a}{b} = \phi$$ </p>

We choose $N$ values of $a$ and $b$ uniformly at random from $(0,1)$ interval. The fraction such that the difference between $\frac{a+b}{a}$, $\frac{a}{b}$ is minimal is our estimate for $\phi$. 

The error in our estimate is less than $\frac{1}{N}$.

# Method to estimate the silver ratio ($\delta_s$)
The silver ratio is another mathematical constant like the golden ratio. It satisfies the quadratic equation $x^2 - 2x -1 = 0$. Its value is $1+\sqrt2$.

For $a$, $b$ with $a>b>0$, we say $a$ is in silver ratio to $b$ if
<p align="center"> $$\frac{2a+b}{a} = \frac{a}{b} = \delta_s$$ </p>

We choose $N$ values of $a$ and $b$ uniformly at random from $(0,1)$ interval. The fraction such that the difference between $\frac{2a+b}{a}$, $\frac{a}{b}$ is minimal is our estimate for $\phi$. 

The error in our estimate is less than $\frac{1}{N}$.

We can use our estimate for $\delta_s$ to get an estimate for $\sqrt2$.

# An alternate method to estimate $\delta_s$ and $\sqrt2$
If we pick a point uniformly at random from a unit square, then the probability that its projection to the principal diagonal is within one unit to one of the vertices is $\frac{2}{\delta_s}$.

The indicator function that checks if the projection of the random point we picked is within unit distance from the vertex is our random variable with mean $\frac{2}{\delta_s}$. We pick $N$ points uniformly at random from the square and the number of points satisfying the condition is our estimate for $\frac{2}{\delta_S}$.

We use this to get an estimate for $\delta_s$ and $\sqrt2$.









