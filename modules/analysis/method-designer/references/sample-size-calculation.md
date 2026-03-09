# Sample Size Calculation Reference

This file provides formulas, R code, effect size guidance, and adjustment factors for sample size and power calculations across common biomedical study designs. It is loaded by method-designer when `design_type = sample_size`. Use this reference to produce a rigorous, publication-ready power analysis with a sample size table across multiple effect sizes, appropriate α and β choices, and documented adjustment factors.

## Formulas by Study Type

### Two-group comparison (independent samples t-test)

```
n = 2 × (Zα/2 + Zβ)² × σ² / δ²
```

Where:
- Zα/2 = 1.96 for α = 0.05 two-tailed (use 1.645 for one-tailed, but default to two-tailed)
- Zβ = 0.842 for 80% power; 1.282 for 90% power
- σ = expected within-group standard deviation (from published literature)
- δ = minimum clinically or biologically meaningful difference between group means

**R code:**
```r
power.t.test(
  delta     = 5,      # expected difference between group means
  sd        = 10,     # expected within-group SD
  sig.level = 0.05,
  power     = 0.80,
  type      = "two.sample",
  alternative = "two.sided"
)
```

Output: `n` per group (round up to nearest integer; do not round down).

### ANOVA (three or more independent groups)

```r
power.anova.test(
  groups       = 3,
  n            = NULL,                         # solve for n per group
  between.var  = var(c(10, 15, 20)),           # variance of the vector of group means
  within.var   = 100,                          # expected within-group variance (σ²)
  sig.level    = 0.05,
  power        = 0.80
)
```

### Survival study (log-rank test, two-group comparison)

```r
# Survival study — log-rank test
# Use G*Power (free software) or the following approximation:
library(survival)
# Required events = (Zα/2 + Zβ)² / (log(HR))²  × 4  (for 1:1 randomization)
# Example: HR = 0.7 (30% risk reduction), α = 0.05, power = 80%
HR <- 0.7
required_events <- 4 * (1.96 + 0.842)^2 / (log(HR))^2
cat("Required events:", ceiling(required_events))
# Adjust total n for expected event rate in control group
# e.g., if 60% event rate: total_n = required_events / 0.6
```

## Effect Size Reference Table

| Study type | Small effect | Medium effect | Large effect | Standard |
|---|---|---|---|---|
| Two-group comparison (Cohen's d) | 0.2 | 0.5 | 0.8 | Cohen 1988 |
| Correlation (Pearson r) | 0.1 | 0.3 | 0.5 | Cohen 1988 |
| ANOVA (Cohen's f) | 0.1 | 0.25 | 0.4 | Cohen 1988 |
| Survival (hazard ratio HR) | 0.9 | 0.7 | 0.5 | — |

For survival studies, HR < 1 indicates benefit in the experimental group; HR = 0.9 is a small effect, HR = 0.5 is large.

## Sample Size Table — Two-Group t-test at 80% Power, α = 0.05

| Cohen's d | n per group | Total n (two groups) |
|---|---|---|
| 0.2 (small) | 197 | 394 |
| 0.3 | 90 | 180 |
| 0.5 (medium) | 64 | 128 |
| 0.8 (large) | 26 | 52 |
| 1.0 | 17 | 34 |

Present a table like this in every sample size plan to show how conclusions depend on assumed effect size.

## Adjustment Factors

- **Dropout / attrition:** Add 15–20% to account for dropout; formula: `n_adjusted = n_calculated / (1 − dropout_rate)`.
- **Interim analysis correction:** Use O'Brien-Fleming boundaries (e.g., α = 0.0294 per look for one interim); automate with the `gsDesign` R package.
- **Multiple primary endpoints:** Apply Bonferroni correction: α per test = 0.05 / k.
- **Animal studies:** Follow 3Rs guidelines; n = 6 per group is typically the minimum justifiable; document with G*Power or the `pwr` R package.

## Common Mistakes to Avoid

- **Using SD from a pilot study of n ≤ 3:** Pilot SD estimates are imprecise; verify against published literature or add a 50% buffer.
- **Defaulting to one-tailed tests without justification:** Use two-tailed tests unless a directional hypothesis was pre-registered before data collection.
- **Ignoring multiple testing correction:** Pre-specified multiple endpoints require a corrected α in the sample size calculation.
- **Rounding down:** Always round the calculated n *up* to the nearest integer.
- **Forgetting to report power calculation inputs:** The Methods section must state α, power, effect size, SD source, and adjustment factors applied.
