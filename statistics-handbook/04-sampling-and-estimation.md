# Chapter 04 — Sampling & Estimation

We study a **sample** to learn about a **population**. A population value is a
**parameter** ($\mu$, $\sigma^2$, $P$); its sample counterpart is a **statistic**
($\bar{x}$, $s^2$, $\hat{p}$). Because every sample differs, a statistic has its own
probability distribution — the **sampling distribution**.

## 4.1 Sampling distribution of the mean

For a random sample of size $n$ from a population with mean $\mu$ and variance $\sigma^2$:

$$E(\bar{x}) = \mu, \qquad Var(\bar{x}) = \frac{\sigma^2}{n}, \qquad SE(\bar{x}) = \frac{\sigma}{\sqrt{n}}$$

The **standard error (SE)** is the standard deviation of the statistic. Larger $n$ → smaller SE → sharper estimate.

## 4.2 Central Limit Theorem (CLT)

> Whatever the shape of the population, the sampling distribution of $\bar{x}$ approaches
> a **Normal** distribution as $n$ grows (rule of thumb: $n \ge 30$):

$$\bar{x} \;\approx\; N\left(\mu,\ \frac{\sigma^2}{n}\right)$$

This is why the Normal distribution sits at the centre of all inference.

## 4.3 Point vs interval estimation

- **Point estimate:** a single value, e.g. $\bar{x} = 52$ kg.
- **Interval estimate:** a range with a stated confidence level.

A good point estimator is **unbiased** ($E(\hat{\theta}) = \theta$), **consistent** and **efficient**.

## 4.4 Confidence interval for a mean

For large $n$ (or $\sigma$ known), a $100(1-\alpha)\%$ confidence interval is:

$$\bar{x} \;\pm\; Z_{\alpha/2} \cdot \frac{\sigma}{\sqrt{n}}$$

| Confidence level | $Z_{\alpha/2}$ |
|---|---|
| 90% | 1.645 |
| 95% | 1.96 |
| 99% | 2.58 |

**Worked example.** A sample of $n = 64$ students has $\bar{x} = 52$ kg with $\sigma = 8$ kg.
95% CI: $52 \pm 1.96 \times \frac{8}{\sqrt{64}} = 52 \pm 1.96 = (50.04,\ 53.96)$ kg.

**Interpretation:** 95% of intervals built this way capture the true $\mu$ — the confidence is in the *procedure*, not in this one interval.

## 4.5 Sample size

For a target margin of error $E$: $\;n = \left( \dfrac{Z_{\alpha/2}\, \sigma}{E} \right)^2$ (round **up**).

---
**Previous →** [Chapter 03: Probability Distributions](03-distributions.md) ·
**Next →** [Chapter 05: Hypothesis Testing](05-hypothesis-testing.md)
