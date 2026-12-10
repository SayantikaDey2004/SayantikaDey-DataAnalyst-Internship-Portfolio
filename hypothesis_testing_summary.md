# Hypothesis Testing Summary

## Executive hypothesis

**H1:** Average transaction value differs between male and female customers.

- **H0:** Male and female mean transaction values are equal.
- **Test:** Welch two-sample t-test (two-sided), appropriate because the groups may have unequal variance.
- **Male:** n = 511, mean = ₹1.4 L, SD = ₹1.2 L
- **Female:** n = 489, mean = ₹1.4 L, SD = ₹1.1 L
- **Test result:** t = 0.683, df = 998.0, p = 0.4950
- **Conclusion:** Fail to reject H0 at alpha = 0.05. The observed mean difference is not statistically significant.

## Secondary hypothesis

**H1:** Average transaction value differs between the 18-25 and 26-35 age bands.

- **H0:** The two age-band mean transaction values are equal.
- **18-25:** n = 158, mean = ₹1.4 L
- **26-35:** n = 219, mean = ₹1.4 L
- **Welch test:** t = 0.485, df = 353.8, p = 0.6281
- **Conclusion:** Fail to reject H0 at alpha = 0.05.

## Category distribution check

A chi-square test of gender against category produced chi-square = 9.094,
df = 4, p = 0.0588. This is not statistically significant at alpha = 0.05,
so there is insufficient evidence that category choice differs by gender in this sample.

## Business conclusion

Do not allocate budget solely on gender or these age bands. Instead, prioritize Electronics,
which generates the largest revenue share, and test targeted offers before scaling.

## Limitations

- This is an observational sample, not a randomized A/B experiment.
- Revenue data is gross sales, not profit.
- Missing ages and cities limit segment completeness.
- January 2026 contains a partial-period entry.
- Repeated customer behavior and acquisition source are unavailable.
