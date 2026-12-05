# Chapter 03 — Probability Distributions

A **random variable** assigns a number to each outcome. Discrete variables use a
**PMF** $P(X = x)$; continuous variables use a **PDF** $f(x)$, where probabilities are areas:

$$P(a \le X \le b) = \int_a^b f(x)\, dx, \qquad \int_{-\infty}^{\infty} f(x)\, dx = 1$$

## 3.1 The three workhorse distributions

| Distribution | Model for | PMF / PDF | Mean | Variance |
|---|---|---|---|---|
| Binomial $B(n, p)$ | Successes in $n$ fixed trials | $P(X{=}x) = \binom{n}{x} p^x (1-p)^{n-x}$ | $np$ | $np(1-p)$ |
| Poisson $P(\lambda)$ | Events in a fixed interval | $P(X{=}x) = \dfrac{e^{-\lambda} \lambda^x}{x!}$ | $\lambda$ | $\lambda$ |
| Normal $N(\mu, \sigma^2)$ | Continuous measurement data | $f(x) = \dfrac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ | $\mu$ | $\sigma^2$ |

## 3.2 Binomial — conditions

1. Fixed number of trials $n$
2. Each trial: success or failure only
3. Constant success probability $p$
4. Trials are independent

**Example.** A coin is tossed 5 times. $P(\text{exactly 3 heads}) = \binom{5}{3}(0.5)^3(0.5)^2 = 10 \times \frac{1}{32} = 0.3125$.

## 3.3 Poisson — when to use it

Events occurring **randomly in time or space** at a constant average rate $\lambda$:
calls per hour at a call centre, defects per metre of cloth, vehicles per minute at a toll plaza.
Signature property: **mean = variance = $\lambda$**.

## 3.4 The Normal distribution

- Bell-shaped, symmetric about $\mu$; Mean = Median = Mode.
- **Standardisation:** $Z = \dfrac{X - \mu}{\sigma} \sim N(0, 1)$ — every normal problem becomes a $Z$-table problem.
- **Empirical rule:**

| Range | Area |
|---|---|
| $\mu \pm 1\sigma$ | 68.27% |
| $\mu \pm 2\sigma$ | 95.45% |
| $\mu \pm 3\sigma$ | 99.73% |

**Example.** Heights are $N(165, 6^2)$. $P(X > 177) = P\left(Z > \frac{177-165}{6}\right) = P(Z > 2) = 1 - 0.9772 = 0.0228$.

## 3.5 Approximation chain

$$\text{Binomial} \xrightarrow[\lambda = np]{n \to \infty,\ p \to 0} \text{Poisson} \qquad \text{Binomial} \xrightarrow{np,\ np(1-p)\ \text{large}} \text{Normal}$$

---
**Previous →** [Chapter 02: Probability](02-probability.md) ·
**Next →** [Chapter 04: Sampling & Estimation](04-sampling-and-estimation.md)
