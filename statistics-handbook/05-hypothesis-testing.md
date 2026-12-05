# Chapter 05 — Hypothesis Testing

A **statistical hypothesis** is a claim about a population parameter. Testing means
deciding, from sample data, whether the claim survives.

## 5.1 The two hypotheses

- **Null hypothesis $H_0$:** the default claim — "no effect, no difference" (e.g. $\mu = 50$).
- **Alternative hypothesis $H_1$:** what we suspect instead — two-sided ($\mu \ne 50$),
  or one-sided ($\mu > 50$ / $\mu < 50$), which also fixes the rejection region.

## 5.2 Two ways to be wrong

| Decision \ Reality | $H_0$ true | $H_0$ false |
|---|---|---|
| Reject $H_0$ | **Type I error** (probability $\alpha$) | Correct (power $= 1-\beta$) |
| Fail to reject $H_0$ | Correct | **Type II error** (probability $\beta$) |

The **level of significance** $\alpha$ (usually 0.05 or 0.01) is the Type I error risk we accept.

## 5.3 The p-value

> The **p-value** is the probability of data at least as extreme as what we observed,
> **assuming $H_0$ is true**.

Decision rule: **reject $H_0$ if p-value $\le \alpha$**. A small p-value says the data
would be surprising under $H_0$ — it is *not* the probability that $H_0$ is true.

## 5.4 The z-test for a mean (large $n$ / $\sigma$ known)

**Steps:**

1. State $H_0$ and $H_1$; fix $\alpha$.
2. Compute the test statistic: $\;Z = \dfrac{\bar{x} - \mu_0}{\sigma / \sqrt{n}}$
3. Find the p-value (or compare $|Z|$ with the critical value $Z_{\alpha/2}$).
4. Decide and conclude **in the context of the problem**.

**Worked example.** A machine should fill packets with $\mu_0 = 500$ g ($\sigma = 10$ g).
A sample of $n = 100$ packets gives $\bar{x} = 497.5$ g. Test at $\alpha = 0.05$, two-sided.

$$Z = \frac{497.5 - 500}{10 / \sqrt{100}} = \frac{-2.5}{1} = -2.5$$

$|Z| = 2.5 > 1.96$ → **reject $H_0$**. The machine is not filling to specification.

## 5.5 Which test when?

| Situation | Test |
|---|---|
| Mean, $\sigma$ known or large $n$ | z-test |
| Mean, $\sigma$ unknown, small $n$ | t-test |
| Proportion | z-test for proportions |
| Association in a contingency table / goodness of fit | Chi-square ($\chi^2$) test |

---
**Previous →** [Chapter 04: Sampling & Estimation](04-sampling-and-estimation.md) ·
**Back to →** [Handbook index](README.md)
