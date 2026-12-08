# n8n Tech Digest Pipeline

A self-hosted, **$0-cost** n8n AI workflow that aggregates developer news from multiple sources, deterministically deduplicates and filters noise, and uses **Google Gemini (`gemini-3.1-flash-lite`)** in a Map-Reduce prompt chain to deliver a curated HTML tech digest directly to **Telegram**.

---

## Pipeline Architecture

```text
[Manual / Scheduled Trigger (9:00 AM)]
       │
       ├──► HTTP Request (Hacker News Top 30) ──┐
       ├──► RSS Feed (.NET Blog) ───────────────┼──► [Merge] ──► [Code: Normalize, Dedupe & Filter (Max 8)]
       └──► RSS Feed (Hugging Face Blog) ───────┘                           │
                                                                            ▼
                        [Send to Telegram (HTML)] ◄── [Reduce: Synthesize] ◄── [IF: Score >= 4] ◄── [Map: Gemini Score & JSON Parser]
