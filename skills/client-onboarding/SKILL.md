---
name: client-onboarding
description: Full DTC brand onboarding sequence — from zero context to brand voice doc, competitor ad analysis, first-purchase offer strategy, and 30-day campaign calendar. Use when a new ecom client is signed and you need to go from nothing to a full strategic foundation fast. Triggers on "onboard [brand]", "new client: [URL]", or "start onboarding for [brand name]".
---

# Playbook 01: New Client Onboarding — DTC Brand

Go from zero to full strategic context in one session. Produces brand voice doc, competitor intel, offer strategy, and campaign calendar.

## When to Use
New ecom/DTC client signed. No existing context loaded. Need deliverables fast.

## Inputs Required
- Brand name
- Brand website URL
- Any existing brand docs, past campaign files, or Notion/Drive access (optional but helpful)

## Sequence

### Step 1 — Brand Discovery
Use `brand-voice:discover-brand`
Search connected platforms (Notion, Drive, etc.) for existing brand docs, style guides, tone references, past campaigns.

### Step 2 — Brand Voice Guidelines
Use `brand-voice:guideline-generation`
Synthesize what was found into a working brand voice doc: tone, vocabulary, messaging pillars, what to avoid.
**Output:** Brand voice reference doc. Feed this into every subsequent step.

### Step 3 — Competitor Ad Analysis
Use `competitive-ads-extractor`
Pull competitor ads from Meta/FB ad library. Map: hook formats, messaging patterns, proof types, offer structures, creative formats.
**Brief:** Filter findings through the brand voice doc from Step 2 — note where competitors are generic vs. where there's a positioning gap.

### Step 4 — Offer Strategy
Use `offer-strategy-builder`
Run full site audit on the brand URL + competitor offer research. Output: client-facing .docx with first-purchase offer recommendations ranked by conversion potential.
**Brief:** Use the competitor gap identified in Step 3 as the positioning lens for the offer recommendation.

### Step 5 — Campaign Calendar
Use `brand-campaign-calendar`
Build the first 30-day email/SMS calendar anchored to the winning offer from Step 4. Include send schedule, segments, and messaging angles per send.
**Brief:** The offer from Step 4 is the anchor. All sends should ladder back to it.

### Step 6 — Voice DNA Pass (all client-facing outputs)
Reference `/CLAUDE/Voice DNA.md` before finalizing any client-facing copy, calendar copy, or offer strategy narrative.
**If no client brand voice file exists:** skip `brand-voice:brand-voice-enforcement` and proceed directly to this step.
Apply: short paragraphs, contractions, physical verbs, specific beats vague, no em dashes, no banned words or structures.
Run every section of copy through the 10 rules. Fail any line that contains a banned word, negation flip, or em dash.

## Output Stack
- Brand voice reference doc
- Competitor ad patterns analysis
- Offer strategy .docx (client-ready)
- 30-day campaign calendar

## Trigger Phrases
- "Onboard [brand name]"
- "New client: [brand URL]"
- "Start onboarding for [brand name]"

## Notes
Run in a single session. Context carries forward between steps automatically.
Do not skip Step 2 — the brand voice doc is the input filter for everything that follows.
