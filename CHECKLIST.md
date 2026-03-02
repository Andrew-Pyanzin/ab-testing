# A/B Test Checklist

## Before the test

- [ ] **Hypothesis** — clear, falsifiable, written down
  - Format: "If we [change], then [metric] will [direction] by [MDE], because [reason]"
- [ ] **Primary metric** — one metric that decides ship or no-ship
- [ ] **Secondary metrics** — guardrail metrics that must not degrade
- [ ] **MDE** — minimum detectable effect agreed with stakeholders
  - Ask: "What's the smallest change worth shipping?"
- [ ] **Sample size calculated** — see `SampleSizeCalculation.ipynb`
- [ ] **Test duration** — minimum 7 days (full weekly cycle), based on sample size
- [ ] **Randomization unit** — user, session, device? Must match the metric unit
- [ ] **Audience** — who is included/excluded (new users, geo, platform)
- [ ] **No conflicts** — no other tests running on the same users and metrics
- [ ] **Logging & tracking** — events are firing correctly in both variants
- [ ] **Rollback plan** — how to stop the test if something goes wrong

## During the test

- [ ] **No peeking** — do NOT check p-values daily and stop early
  - If you must monitor, use sequential testing (alpha-spending)
- [ ] **SRM check** — sample ratio matches expected split (run daily)
- [ ] **No changes** — do not modify the treatment mid-test
- [ ] **Monitor guardrails** — crash rate, latency, error rate stable
- [ ] **Full duration** — let the test run for the planned number of days

## After the test

- [ ] **SRM final check** — run chi-square test on group sizes
- [ ] **Primary metric** — run the appropriate test:
  - Conversion → Z-test for proportions
  - Revenue/time → Welch's t-test or Mann-Whitney
  - Categories → Chi-square
- [ ] **Confidence interval** — report CI, not just p-value
- [ ] **Multiple comparisons** — apply Bonferroni if testing multiple metrics
- [ ] **Practical significance** — is the lift worth the engineering/maintenance cost?
- [ ] **Segment check** — does the effect hold across key segments (platform, geo)?
- [ ] **Document results** — write up findings regardless of outcome
- [ ] **Decision** — ship, iterate, or kill — with reasoning

## Common mistakes

| Mistake | Why it's bad |
|---------|-------------|
| Stopping early when p < 0.05 | Inflates false positive rate to 20-30% |
| No MDE before the test | You don't know what sample size you need |
| Testing many metrics, no correction | 5 metrics at alpha=0.05 → 23% false positive |
| Ignoring SRM | Bad split = all results are invalid |
| Using one-tailed test without justification | Hides negative effects |
| "The test was not significant, so there's no difference" | Absence of evidence ≠ evidence of absence |
