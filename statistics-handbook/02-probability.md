# Chapter 02 — Probability

Probability measures **uncertainty**: a number between 0 (impossible) and 1 (certain)
assigned to an event $A$ in a sample space $S$:

$$P(A) = \frac{n(A)}{n(S)} \quad \text{(classical definition, equally likely outcomes)}$$

## 2.1 Axioms

1. $0 \le P(A) \le 1$ for every event $A$
2. $P(S) = 1$
3. For mutually exclusive events: $P(A \cup B) = P(A) + P(B)$

## 2.2 The addition rule

$$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$

The last term corrects the **double counting** of the overlap. If $A$ and $B$ are
mutually exclusive, $P(A \cap B) = 0$ and the rule reduces to axiom 3.

Complement: $P(A') = 1 - P(A)$.

## 2.3 Conditional probability & multiplication rule

The probability of $A$ **given that $B$ has already happened**:

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}, \qquad P(B) > 0$$

Multiplication rule:

$$P(A \cap B) = P(B) \cdot P(A \mid B) = P(A) \cdot P(B \mid A)$$

**Independence:** $A$ and $B$ are independent if and only if

$$P(A \cap B) = P(A) \cdot P(B) \quad \Longleftrightarrow \quad P(A \mid B) = P(A)$$

## 2.4 Bayes' theorem

For a partition $B_1, B_2, \dots, B_k$ of the sample space:

$$P(B_i \mid A) = \frac{P(A \mid B_i)\, P(B_i)}{\sum_{j=1}^{k} P(A \mid B_j)\, P(B_j)}$$

**Worked example.** A factory has two machines: $M_1$ makes 60% of items with 2% defective,
$M_2$ makes 40% with 3% defective. An item is defective — what is the probability it came from $M_1$?

$$P(M_1 \mid D) = \frac{0.02 \times 0.60}{0.02 \times 0.60 + 0.03 \times 0.40} = \frac{0.012}{0.024} = 0.50$$

## 2.5 Expectation

For a discrete random variable $X$ taking values $x_i$ with probabilities $p_i$:

$$E(X) = \sum_i x_i p_i, \qquad Var(X) = E(X^2) - [E(X)]^2$$

Key properties: $E(aX + b) = aE(X) + b$ and $Var(aX + b) = a^2 Var(X)$.

---
**Previous →** [Chapter 01: Descriptive Statistics](01-descriptive-statistics.md) ·
**Next →** [Chapter 03: Probability Distributions](03-distributions.md)
