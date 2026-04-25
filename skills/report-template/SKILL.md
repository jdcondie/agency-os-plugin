---
name: report-template
description: Automated report template population — live API data pull, KPI table with delta calculations, trend analysis, and client .docx. Highest ROI task in the catalog (16.00). Use when it's reporting period and you need period-over-period KPI tables auto-populated, not manually assembled. Requires Meta Ads API + Shopify API. Triggers on "populate report for [client] — [period]", "build the KPI report for [client]", or "auto-populate the report template for [brand]".
---

# Playbook 11: Automated Report Template Population

Highest ROI task in the catalog (16.00). Auto-populates KPI tables with live data, deltas, and benchmarks.

## When to Use
It's reporting period. Need period-over-period KPI tables populated with real data, delta calculations, and benchmarks — not manually assembled.

## API Dependencies
- Meta Ads API (required)
- Shopify API (required for revenue data)
- Google/TikTok Ads API (optional — for full channel coverage)

**If APIs not yet connected:** Use Playbook 08 (Performance Pulse) as the file-based bridge.
**Unblocking note:** Connect Meta Ads API first. That single connection unlocks this playbook + Playbook 09 (ROI 9.33) + Shopify data pull (ROI 8.00) simultaneously.

## Inputs Required
- Client account IDs (Meta, Shopify, Google/TikTok)
- Reporting period + comparison period
- KPI targets per metric

## Sequence

### Step 1 — Pull Live Data (API)
Pull from: Meta Ads API + Shopify API → structured JSON/CSV feed per client account.
Metrics: spend, impressions, clicks, CPA, ROAS, revenue, AOV, conversion rate, by campaign and channel.

### Step 2 — Populate Template + Calculate Deltas
Use `xlsx`
Load data into report template. Calculate: current vs. prior period deltas, spend vs. budget variance, CPA vs. target. Apply RAG status (red/yellow/green) per KPI.
**Output:** Fully populated KPI table with delta calculations.

### Step 3 — Trend Analysis
Use `marketing:performance-analytics`
Run trend analysis on populated data. Identify which KPIs are meaningful signals vs. noise. Flag anomalies.

### Step 4 — Formatted Report
Use `marketing:performance-report`
Generate report with key insights, trend direction, anomaly callouts, and optimization recommendations.

### Step 5 — Voice DNA Pass
Reference `/CLAUDE/Voice DNA.md` before writing the narrative layer.
**If no client brand voice file exists:** Voice DNA is the only filter. No other voice check needed.
Numbers stay as numbers. Narrative copy: short paragraphs, physical verbs, no em dashes, no banned words, contractions.
"Spend dropped $4,200 week-over-week" beats "there was a notable decrease in expenditure."

### Step 6 — Client .docx
Use `docx`
Package as polished client-facing .docx with narrative layer: what the data says, what it means, what changes next.

## Output Stack
- Auto-populated KPI table with delta calculations and RAG status
- Trend analysis with signal vs. noise distinction
- Formatted performance report
- Client-facing .docx narrative

## Trigger Phrases
- "Populate report for [client] — [period]"
- "Build the KPI report for [client]"
- "Auto-populate the report template for [brand]"
