# Chapter 01 — Descriptive Statistics

Descriptive statistics **summarises and describes** a data set. Before any analysis,
we need two things: a *typical* value (central tendency) and a *spread* (dispersion).

## 1.1 Types of data

| Type | Meaning | Examples |
|---|---|---|
| Qualitative | Categories, no numeric value | Gender, blood group |
| Quantitative — discrete | Countable values | Number of students |
| Quantitative — continuous | Measurable, any value in a range | Height, weight |

## 1.2 Measures of central tendency

**Arithmetic Mean (AM)** — for raw data $x_1, x_2, \dots, x_n$:

$$\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n} \qquad \text{Grouped: } \bar{x} = \frac{\sum f_i x_i}{\sum f_i}$$

**Geometric Mean (GM)** and **Harmonic Mean (HM)**:

$$GM = \left( \prod_{i=1}^{n} x_i \right)^{1/n} \qquad HM = \frac{n}{\sum_{i=1}^{n} \frac{1}{x_i}}$$

For positive data: **AM ≥ GM ≥ HM**, with equality only when all values are equal.

**Median** — the middle value of ordered data. For grouped data:

$$\text{Median} = L + \frac{\frac{N}{2} - F_c}{f_m} \times c$$

where $L$ = lower limit of the median class, $F_c$ = cumulative frequency before it, $f_m$ = its frequency, $c$ = class width.

**Mode** — the most frequent value. For grouped data:

$$\text{Mode} = L + \frac{f_1 - f_0}{2f_1 - f_0 - f_2} \times c$$

**Empirical relation** (for a moderately skewed distribution):

$$\text{Mode} = 3 \times \text{Median} - 2 \times \text{Mean}$$

## 1.3 Measures of dispersion

| Measure | Formula |
|---|---|
| Range | $\text{Maximum} - \text{Minimum}$ |
| Quartile Deviation | $\dfrac{Q_3 - Q_1}{2}$ |
| Mean Deviation | $\dfrac{\sum \|x_i - \bar{x}\|}{n}$ |
| Variance | $\sigma^2 = \dfrac{\sum (x_i - \bar{x})^2}{n} = \dfrac{\sum x_i^2}{n} - \bar{x}^2$ |
| Standard Deviation | $\sigma = \sqrt{\sigma^2}$ |
| Coefficient of Variation | $CV = \dfrac{\sigma}{\bar{x}} \times 100\%$ |

**Worked example.** Data: 4, 8, 6, 10, 7 → $\bar{x} = 7$,
$\sum(x_i-\bar{x})^2 = 9+1+1+9+0 = 20$, so $\sigma^2 = 20/5 = 4$ and $\sigma = 2$.

## 1.4 Skewness

Skewness measures **asymmetry** of a distribution.

- **Symmetric:** Mean = Median = Mode
- **Positively skewed:** Mean > Median > Mode (long right tail)
- **Negatively skewed:** Mean < Median < Mode (long left tail)

Karl Pearson's coefficient: $\;S_k = \dfrac{\bar{x} - \text{Mode}}{\sigma}$

---
**Next →** [Chapter 02: Probability](02-probability.md)
