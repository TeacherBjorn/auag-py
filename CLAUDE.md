# CLAUDE.md – AUAG NAV Calculator

This document provides guidance for AI assistants working on this codebase.

## Project Overview

**AUAG NAV Calculator** is a Python tool that calculates the estimated daily Net Asset Value (NAV) change for a portfolio of precious metals mining stocks. It fetches closing price data from the Yahoo Finance API, computes weighted percentage changes across 14 holdings, and reports results either to the console or as a Home Assistant push notification.

The project exists in two flavors:
- **`auag_nav.py`** – standalone script for manual runs
- **`auagha`** – Home Assistant AppDaemon class for automated daily scheduling

## Repository Structure

```
auag-py/
├── auag_nav.py       # Standalone script (manual runs, console output)
├── auagha            # AppDaemon app class (Home Assistant integration)
├── readme.md         # Setup guide in Norwegian
└── CLAUDE.md         # This file
```

No build system, package manager, test suite, or CI/CD configuration exists.

## Running the Standalone Script

```bash
# Install the single dependency if needed
pip install requests

# Run the NAV report
python auag_nav.py
```

Output is printed to stdout in Norwegian, showing each stock's daily percentage change and a weighted portfolio total.

## Home Assistant / AppDaemon Deployment

1. Copy `auagha` to `/config/appdaemon/apps/auag_nav.py` on the Home Assistant host.
2. Add to `/config/appdaemon/apps/apps.yaml`:
   ```yaml
   auag_nav:
     module: auag_nav
     class: AUAGNav
   ```
3. Update the notify service name in `run_report()`:
   ```python
   "notify/mobile_app_din_telefon"  # replace with your actual service
   ```
4. Restart AppDaemon. The app will run automatically at **22:30** daily.

To test immediately, temporarily add `self.run_report({})` inside `initialize()`, restart AppDaemon, then remove it.

## Key Configuration Points

All configuration lives at the top of each file as module-level constants:

| Constant | Purpose |
|---|---|
| `HOLDINGS` | Dict of `ticker -> (display_name, weight)` for all 14 positions |
| `INVESTED_AMOUNT_NOK` | Total portfolio value in NOK; set to `0` (disables currency display) |
| `HEADERS` | User-Agent header used for Yahoo Finance requests |

To add or remove a stock, edit `HOLDINGS`. Weights are decimals (e.g., `0.08` = 8%). The weights do not need to sum to 1.0 — the code normalises them by summing only the weights of stocks that returned data.

The daily run time is configured in `initialize()`:
```python
self.run_daily(self.run_report, "22:30:00")
```

## Data Flow

```
Yahoo Finance API (v8/finance/chart, 2d range, 1d interval)
  → last two closing prices
  → (today - yesterday) / yesterday * 100  → percent change
  → weighted sum / weight sum              → portfolio NAV change
  → console print (standalone) or push notification (AppDaemon)
```

A `0.5 s` sleep is inserted between each ticker request to avoid Yahoo Finance rate-limiting.

## Error Handling Conventions

- `get_close_change_percent()` returns `None` on any failure (network error, missing data, HTTP error).
- Stocks returning `None` are excluded from the weighted average but still appear in output as `ingen data`.
- If **all** stocks fail, the script prints/returns a fallback message instead of crashing.
- Exceptions are caught broadly (`except Exception`) — intentional for resilience in unattended operation.

## Code Style

- Python 3.10+ (uses `float | None` union type syntax).
- 4-space indentation, PEP 8 naming conventions (`snake_case`).
- No linting or formatting tools are configured; keep existing style when editing.
- Output strings and log messages are in Norwegian — maintain this convention.

## Dependencies

| Library | Used for |
|---|---|
| `requests` | HTTP calls to Yahoo Finance |
| `time` | `sleep()` between requests |
| `appdaemon.plugins.hass.hassapi` | AppDaemon base class (only in `auagha`) |

No `requirements.txt` or `pyproject.toml` exists. The only third-party dependency for the standalone script is `requests`.

## What to Avoid

- Do not add a test suite, CI configuration, or package management files unless explicitly asked.
- Do not refactor the two files into a shared module — the duplication is intentional (each file is deployed independently).
- Do not change output language from Norwegian.
- Do not remove the `time.sleep(0.5)` between ticker fetches — it prevents Yahoo Finance rate-limiting.
- Do not rename `auagha` to `auagha.py` — the filename without extension is how it is currently tracked in git; renaming requires updating the AppDaemon deployment instructions in `readme.md`.
