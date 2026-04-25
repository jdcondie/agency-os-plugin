---
name: agency-new-biz
description: Agency new business pipeline — ICP definition, lead prospecting, lead enrichment, competitive brief per target, offer gap audit, sequence load or personal email draft. Use when pursuing new DTC/ecom brand clients and needing to go from target ICP to personalized outreach in one session. Triggers on "new biz sprint", "prospect for new clients", or "find and pitch [vertical] brands".
---

# Playbook 04: Agency New Business — Prospect to Proposal

From ICP to personalized outreach with a specific hook in one session.

## When to Use
Actively pursuing new agency clients. Need to find targets, enrich contacts, find the hook, and load outreach.

## Inputs Required
- ICP description: vertical, brand size, geography, spend signals
- Your service offer / agency positioning
- Whether to load to Apollo sequence or send manual email

## Sequence

### Step 1 — Prospect
Use `apollo:prospect`
Define ICP and pull ranked list of DTC/ecom brands that match. Filter by: vertical, employee count, tech stack signals, geography.
**Output:** Ranked lead list of target companies.

### Step 2 — Enrich Top Targets
Use `apollo:enrich-lead`
Deep enrich the top 3-5 companies: decision-maker contacts, titles, emails, phone numbers, company intel.
**Output:** Contact cards for outreach.

### Step 3 — Competitive Brief per Target
Use `marketing:competitive-analysis`
Quick competitive snapshot per target brand: their market position, what they're doing in ads/CRO, and their likely pain points.
**Output:** Brief per target. Feeds the hook in Step 4.

### Step 4 — Offer Gap Audit
Use `offer-strategy-builder`
Run a lite offer audit on each target's site. Find the obvious gap — weak entry offer, no trial, friction above the fold, missing proof.
**This is your pitch hook.** Specific diagnosis converts. Generic outreach dies.
**Output:** 1-2 sentence gap finding per target.

### Step 5 — Voice DNA Pass
Reference `/CLAUDE/Voice DNA.md` before writing any outreach copy — sequence messages or personal email.
**If no client brand voice file exists:** skip `brand-voice:brand-voice-enforcement` — outreach is written in Jay's voice regardless.
Apply: short paragraphs, contractions, physical verbs, specific over vague, no em dashes, no banned structures.
Outreach especially: no preamble, no "I'd be happy to help," get to the observation in sentence 1.

### Step 6 — Load Sequence or Draft Email
**Option A — Sequence:** Use `apollo:sequence-load`
Load enriched contacts into Apollo outreach sequence. Personalize each enrollment with the gap finding from Step 4.

**Option B — Personal email:** Use `jay-email-drafter`
Draft a direct personal outreach email. Lead with the gap finding. Make it feel like a cold observation, not a cold pitch.

## Output Stack
- Ranked lead list with contact data
- Competitive brief per target
- Offer gap finding per target (your hook)
- Contacts loaded to sequence OR personal email drafted and ready to send

## Trigger Phrases
- "New biz sprint — [vertical or brand name]"
- "Prospect for new clients — [ICP description]"
- "Find and pitch [vertical] brands"

## Notes
Step 4 is the highest-leverage step. The more specific the gap finding, the higher the reply rate.
Do not skip the audit — "I noticed X on your site" converts. "We help brands like yours" does not.
