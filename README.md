# ✈️ AI Travel Deal Optimizer

> **Ship to Prod 2026** — Solo hackathon build by Liu

An AI agent that picks the best-value flight from real-scraped data, explains its reasoning in plain English, and generates an **ACP / Stripe** checkout payload — all in one shot.

---

## What It Does

| Step | What happens |
|------|-------------|
| 1 | **Scrape** — TinyFish browser automation pulls live flight data from the web |
| 2 | **Reason** — Claude 3.5 Sonnet analyzes price, duration, stops, miles & refundability against the user's intent |
| 3 | **Decide** — Returns a structured JSON verdict (`best_airline`, `reasoning`, `saved_vs_alternative`, `confidence`) |
| 4 | **Checkout** — Generates a valid ACP payload for Stripe agentic commerce |
| 5 | **Demo UI** — Polished dark-theme web app shows the full pipeline live |

**Route analyzed:** SFO → JFK · April 30, 2026 · 5 flights compared  
**Winner: Delta ($214)** — only direct + refundable option under $230, earning 4,200 miles

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| AI Reasoning | Claude 3.5 Sonnet (Anthropic API) |
| Web Scraping | TinyFish real browser automation |
| Agentic Checkout | ACP — OpenAI + Stripe spec `2026-01-30` |
| Demo UI | Vanilla HTML/CSS/JS + Tailwind CDN |
| Notebook | Jupyter — Python 3 |

---

## How to Run

### Demo web app (zero dependencies)

```bash
# Option 1 — open directly
open demo/index.html

# Option 2 — serve locally
python3 -m http.server 8080
# then visit http://localhost:8080/demo/
```

Click **"🧠 Run AI Analysis"** to see the full pipeline in action.

### Full Jupyter notebook

```bash
pip install anthropic pandas requests jupyter
jupyter notebook AI_Travel_Optimizer_FINAL.ipynb
```

1. Paste your Anthropic API key in **Cell 3**
2. Run all cells in order (Cell 1 → 2 → 3 → 4)
3. Optional: run **Cell 5** to see real TinyFish web scraping live

Get a free API key (includes $5 credit) at [console.anthropic.com](https://console.anthropic.com).

---

## ACP Payload Format

The app generates a checkout payload conforming to the OpenAI + Stripe Agentic Commerce Protocol:

```json
{
  "protocol": "acp",
  "version": "2026-01-30",
  "agent_id": "travel-deal-optimizer-v1",
  "checkout_session": {
    "items": [{ "id": "flight-delta-sfo-jfk", "unit_price_cents": 21400, ... }],
    "capabilities": {
      "payment": {
        "handlers": [{ "psp": "stripe", "name": "dev.acp.tokenized.card", ... }]
      }
    }
  }
}
```

---

## Project Structure

```
Hackathon/
├── demo/
│   └── index.html                   # Standalone demo web app
├── AI_Travel_Optimizer_FINAL.ipynb  # Full Jupyter notebook with outputs
├── main.py                          # (entry point placeholder)
└── README.md
```

---

## Why Delta Wins

| Airline | Price | Stops | Miles | Refundable | Verdict |
|---------|------:|------:|------:|:----------:|---------|
| Spirit | $89 | 2 | 0 | ❌ | False bargain — 9h 40m red-eye |
| Southwest | $159 | 1 | 2,400 | ❌ | Cheap but inflexible |
| United | $189 | 0 | 3,100 | ❌ | Good but no refund |
| **Delta** | **$214** | **0** | **4,200** | **✅** | **🏆 Best value** |
| Alaska | $231 | 0 | 5,500 | ✅ | $17 extra for 17 fewer minutes |

---

*Built with ❤️ for Ship to Prod 2026*
