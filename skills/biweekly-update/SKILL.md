---
name: biweekly-update
description: Biweekly client update production — data structuring, performance analysis, full report, client-facing narrative, brand voice application, and .docx packaging. Use when producing a polished client-facing performance summary with strategic framing every two weeks. Triggers on "biweekly update for [client]", "build the client update for [brand] — [period]", or "performance update for [client]".
---

# Playbook 09: Client-Facing Biweekly Update

Compresses 4 hours of manual update work into one session. Data → analysis → client narrative → branded .docx.

## When to Use
It's update week. Need to produce a polished, client-facing performance summary with strategic framing. Not a data dump — a decision brief.

## Inputs Required
- Client name + period (e.g., March 1-14)
- Performance data: CSV export OR live API feed if connected
- Client's known concerns or questions this period (if any)

## Sequence

### Step 1 — Structure the Data
Use `xlsx` (skip if API is live and data is already structured)
Load exported performance data. Build comparison table: current vs. prior period, vs. targets. RAG status per KPI.

### Step 2 — Identify Key Signals
Use `marketing:performance-analytics`
Analyze the period's results. Identify the 2-3 signals that actually matter: what's working, what's off, what changed vs. prior period.
**Output:** 2-3 key signals with supporting data. Not a full audit — just what the client needs to know.

### Step 3 — Full Performance Report
Use `marketing:performance-report`
Generate the full report: channel breakdowns, trends, anomaly flags, optimization recommendations.
**This is the internal layer.** The client-facing narrative comes next.

### Step 4 — Client-Facing Narrative
Use `marketing:draft-content`
Write the client update in plain language. Structure: what happened → why it matters → what changes next.
**The brief:** "What are the 2-3 things this client needs to understand, and what action follows from each?" Write a decision brief, not a data recap.

### Step 5 — Brand Voice + Voice DNA Pass
Use `brand-voice:brand-voice-enforcement`, then cross-reference `/CLAUDE/Voice DNA.md`.
**If no client brand voice file exists:** skip `brand-voice:brand-voice-enforcement` and apply Voice DNA only.
Brand voice check first (if file exists). Then apply Voice DNA on top: short paragraphs, physical verbs, no em dashes, contractions, specific numbers over vague summaries.
The narrative sections especially: write like a sharp human talking to a smart client, not a consultant presenting a slide deck.

### Step 6 — Package as .docx
Use `docx`
Format as a polished client .docx. Ready to send or walk through on a call.

## Output Stack
- Structured data table (Step 1)
- 2-3 key signals (internal)
- Full performance report (internal)
- Client-facing narrative (plain language, strategic)
- Brand-aligned .docx ready to send

## Trigger Phrases
- "Biweekly update for [client name] — [period]"
- "Build the client update for [brand] — [period]"
- "Performance update for [client]"

## Notes
Step 4 is where most manual time is spent. The narrative brief is: what do they need to decide, and what supports that decision?
This playbook is partially runnable today with file input. Fully automated once Meta API is connected.
