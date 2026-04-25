# Briefing Desk

A calm, useful morning briefing delivered to your Telegram — calendar overview, message triage, forex position tracking, follow-ups, and a clear plan for the day.

Created for [OpenClaw](https://openclaw.ai) agents. Works with Nicole, Jack, or any OpenClaw agent.

---

## What it does

Every morning at your chosen time, Briefing Desk delivers a structured message to your Telegram:

- **Today at a glance** — key events, timing pressure, priorities
- **Open positions** (forex) — live pips to TP/SL, no API key required
- **Message triage** — highlights overnight messages needing attention
- **Follow-ups** — loose ends from yesterday
- **Suggested first moves** — practical order of action
- **Watch-outs** — clashes, delays, anything likely to create friction

## Features

- Works with any OpenClaw agent
- Free forex exchange rate API (no key needed)
- Fully offline-capable data (positions.json)
- Teleprompter-style morning delivery
- Calm, chief-of-staff tone — no hype, no drama

## Installation

### Via ClawHub (recommended)

```bash
clawhub install briefing-desk
```

### Manual

Copy the `briefing-desk` folder into your OpenClaw workspace `skills/` directory.

## Setup

1. Install the skill (see above)
2. Set a cron job in OpenClaw for your desired briefing time:
   ```
   0 7 * * * Europe/London
   ```
3. (Optional) Create `positions.json` in your workspace root for forex tracking:
   ```json
   [
     {
       "pair": "AUDNZD",
       "direction": "Long",
       "entry": 1.20432,
       "tp": 1.23394,
       "sl": 1.17409
     }
   ]
   ```
4. Ensure your Telegram channel is active for delivery

## Example Output

```
BRIEFING DESK

Today at a glance
- Saturday — no market sessions open
- AUDNZD position quietly running in the background

Open positions
- AUDNZD Long @ 1.20432 | Current: 1.21704
- Up 127 pips (+42.9% to TP)
- TP: 1.23394 (169 pips away) | SL: 1.17409 (429 pips above)
- No action needed — trade is developing as expected

Suggested first moves
1. Rest up — recovering from illness
2. Check in if energy allows

Watch-outs
- AUDNZD gap risk over the weekend
```

## License

MIT-0 — Free to use, modify, and redistribute. No attribution required.

---

_Built for humans who trade better when they start their day clear._
