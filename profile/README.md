# Olympus Capital

Systematic FX trading. Strategies are signal generators — they must
survive validation before they get capital.

## Projects

- **signal-lab** — the strategy audit gauntlet. Real backtests at every
  stage (data integrity → param sweep → MC classifier → LEAN cost
  replay → robustness → report); no formula-derived metrics, no
  synthetic cost models in the verdict path.

## Methodology axiom

Every number on a verdict comes from an actual backtest. If a metric
cannot be measured on real data, the audit returns
`insufficient_data` rather than estimating.
