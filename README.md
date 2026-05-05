# Monday Report

A free prompt template that turns three CSV exports — Meta Ads, Google Ads, and Shopify — into a structured weekly performance report.

No API access. No tools to buy. No code to install. Paste the prompt into Claude / ChatGPT / Gemini, paste your CSVs, get a report.

---

## What you get

A clean Markdown report with:
- Combined totals across all channels
- Per-channel breakdown (spend, revenue, ROAS, CPA)
- Top 5 campaigns by spend
- Top 5 products by revenue
- Funnel summary
- Three data-grounded observations including a recommended action

See [examples/example-output.md](./examples/example-output.md) for what the output looks like.

## How to use it

### 1. Export your data

You don't need API access — every platform has a native CSV export. Last 7 days, default columns, you're done.

| Platform | Where |
|---|---|
| **Meta** | Ads Manager → Campaigns → date range = "Last 7 days" → Export → CSV |
| **Google Ads** | Campaigns → Reports → Download → CSV (default view, last 7 days) |
| **Shopify** | Analytics → Reports → "Sales by product" → date range = same week → Export |

The prompt is column-tolerant. If your export is missing something it needs (like Purchase ROAS or Conv. value), the report will tell you exactly which column to add to next week's export — it won't guess.

You can use any subset of the three. If you only run Meta, just paste Meta. The prompt skips sections it has no data for.

### 2. Open the prompt

Copy the contents of [prompt.md](./prompt.md). Replace the date-range placeholder with the actual range your CSVs cover (e.g. `Apr 27 – May 3, 2026`).

### 3. Paste into your AI of choice

Claude, ChatGPT, or Gemini all work. Paste the prompt, then below it paste your CSVs, labeled like:

```
META:
[paste Meta CSV here]

GOOGLE:
[paste Google CSV here]

SHOPIFY:
[paste Shopify CSV here]
```

### 4. Get your report

The model returns the formatted Markdown report. Copy it into your client email, Notion doc, Slack, or wherever you send weekly updates.

## Why this exists

If you run weekly performance reports for clients or for an in-house brand, you probably spend 4–6 hours every Monday pulling tabs, copying numbers, formatting the deck, and writing the recap.

This prompt collapses that to ~20 minutes — export, paste, send.

## What it doesn't do

- It doesn't pull the data automatically (that requires API integrations, which are real but more involved to set up)
- It doesn't compare to last week unless you also paste last week's CSVs alongside
- It doesn't replace strategic thinking — it formats and summarizes; you decide what to do with the read

If you want the **fully automated version** that runs on its own every Monday morning, hits the APIs, generates the report, and sends it to the client — that's [The Operator](https://course.operatorstack.app), my course on building AI-native marketing operations.

The manual version (this repo) covers ~80% of the value. The automated version saves the remaining time and runs while you sleep.

## License

MIT. Use it, fork it, share it.
