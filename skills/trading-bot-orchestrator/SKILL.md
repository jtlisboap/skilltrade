---
name: trading-bot-orchestrator
description: Coordinate end-to-end trading-bot work across strategy ideation, market data preparation, backtesting, validation, risk management, position sizing, execution realism, journaling, and post-trade review. Use when Claude Code is designing, implementing, auditing, or improving an automated trading system and needs to choose the right specialized trading skills in the right order instead of treating research, code, and risk as separate conversations.
---

# Trading Bot Orchestrator

Build the bot as a governed system, not a pile of indicators.

## Operating Sequence

Use this order unless the user explicitly asks for a narrower task:

1. Clarify the market, timeframe, instrument, execution venue, and objective.
2. Define the edge hypothesis before writing strategy code.
3. Prepare and validate the data.
4. Backtest the idea.
5. Stress-test generalization and overfitting.
6. Size positions from risk, not conviction.
7. Add execution realism before trusting results.
8. Produce a build plan for the live bot.
9. Journal outcomes and feed lessons back into the next iteration.

Never jump from idea straight to live execution.

## Skill Routing

Choose the minimum useful set:

| Need | Prefer |
| --- | --- |
| Clean candles, resampling, gaps | `ohlcv-processing` |
| Indicators and feature creation | `pandas-ta` |
| Strategy template and research framing | `strategy-framework` |
| Fast vectorized backtests | `vectorbt` |
| Robust out-of-sample validation | `walk-forward-validation` |
| Backtest critique and design review | `backtest-expert` |
| Technical chart reasoning | `technical-analyst` |
| Portfolio metrics and drawdowns | `portfolio-analytics` |
| Risk constraints | `risk-management` |
| Trade size calculation | `position-sizing` or `position-sizer` |
| Costs, fills, and practical execution drag | `slippage-modeling` |
| Charts and report artifacts | `trading-visualization` |
| Experiment memory and review | `trade-journal`, `trader-memory-core` |
| Multi-step research pipeline | `edge-pipeline-orchestrator` |

## Decision Gates

Require a clean answer at each gate:

1. **Edge gate** — What market behavior is being exploited, and why should it persist?
2. **Data gate** — Are timestamps, gaps, look-ahead risks, and survivorship issues handled?
3. **Backtest gate** — Are assumptions explicit, metrics complete, and baselines included?
4. **Validation gate** — Does the edge survive walk-forward or other out-of-sample tests?
5. **Risk gate** — Are max loss, leverage, concentration, and kill-switch rules defined?
6. **Execution gate** — Do fees, slippage, latency, and partial fills materially change the result?
7. **Deployment gate** — Is the live architecture observable, testable, and rollback-safe?

If a gate fails, route back to the smallest earlier step that repairs it.

## Default Deliverable

When the user asks to build or improve a bot, return:

1. strategy thesis
2. required data
3. research workflow
4. backtest plan
5. risk model
6. execution assumptions
7. implementation architecture
8. acceptance tests
9. failure modes
10. next experiment

Keep speculative language separate from verified evidence.

## Hard Rules

- Treat paper trading as a separate stage, not proof of production readiness.
- Do not optimize parameters before establishing a baseline.
- Do not trust a backtest without realistic costs.
- Do not recommend live deployment without explicit stop conditions.
- Prefer fewer, stronger signals over fragile indicator stacks.
- Prefer explainable systems before ML-heavy systems unless the user has data, infra, and a real reason.

## Common Workflows

### Build a new strategy

Use `strategy-framework` → `ohlcv-processing` → `pandas-ta` → `vectorbt` → `walk-forward-validation` → `portfolio-analytics` → `risk-management` → `position-sizing` → `slippage-modeling` → `trade-journal`.

### Audit an existing bot

Use `backtest-expert` first, then inspect data quality, validation method, sizing, and execution realism. End with a ranked defect list and the smallest repair path.

### Turn a manual setup into automation

Use `technical-analyst` to formalize the discretionary pattern, convert it into explicit rules with `strategy-framework`, then validate with the normal research pipeline.

## References

Read [workflow-checklists.md](references/workflow-checklists.md) when the task is large, ambiguous, or near deployment.
