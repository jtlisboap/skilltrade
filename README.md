# Claude Trading Bot Pack

Curated Claude Code skill pack for building serious trading bots.

## Included

### Core research and trading

- `ohlcv-processing`
- `pandas-ta`
- `vectorbt`
- `walk-forward-validation`
- `portfolio-analytics`
- `risk-management`
- `position-sizing`
- `slippage-modeling`
- `strategy-framework`
- `trade-journal`
- `trading-visualization`

### Trader workflow

- `backtest-expert`
- `technical-analyst`
- `position-sizer`
- `trader-memory-core`
- `edge-pipeline-orchestrator`

### Custom

- `trading-bot-orchestrator`

## Install for Claude Code

Copy the folders inside `skills/` into your Claude Code skills directory.

## Design intent

This pack is intentionally compact. It covers:

`idea -> data -> backtest -> validation -> risk -> sizing -> execution realism -> review`

The custom `trading-bot-orchestrator` skill is the coordination layer that keeps the rest of the pack from behaving like isolated specialists.

## Third-party sources

This repository bundles selected MIT-licensed skills from:

- AGIPro `claude-trading-skills`
- TraderMonty `claude-trading-skills`

See `THIRD_PARTY_NOTICES.md` and `third-party-licenses/`.
