# AGENTS.md — openrouter-price-bot

- **Purpose:** Track prices and discounts (`>= 5%`) for `z-ai/glm-5.2` by provider `Baidu` (`fp4`, `fp8`) on OpenRouter with Telegram alerts.
- **Stack:** Python (`requests`; CI uses Python `3.10`), runs in GitHub Actions.
- **Entrypoint:** `main.py` — queries `openrouter.ai/api/v1/models/z-ai/glm-5.2/endpoints` and diffs against prior state.
- **Key Files & Output:** `price_state.json` (active price state and `discount_active` flag, committed to `main`), `last_price.json` (legacy state file).
- **Constraints & Env:** Requires `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID`; `10`s HTTP timeout; exits without writing if no prices found.
- **Trigger:** `.github/workflows/check.yml` runs via `workflow_dispatch` only (no `schedule`).

## Recent Changes
- 2026-11-26 (`c2406cc`, `f11f540`): Automated price state updates in `price_state.json` (`Update price state`).
- 2026-10-19 (`3951d98`, `31e7f7b`): Updated GitHub Actions workflow in `.github/workflows/check.yml`.
- 2026-10-19 (`77c4171`): Refined price checking and alert logic in `main.py`.
- 2026-10-09 (`bbcf0c1`): Reworked discount calculation and state handling in `main.py`.
