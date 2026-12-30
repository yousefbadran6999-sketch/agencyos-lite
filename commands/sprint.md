---
description: Run the complete AgencyOS Lite workflow — Brand Positioning + 7-Day Content Sprint (calendar CSV + 7 native post drafts).
---

# /agencyos-lite:sprint — Brand Clarity & 7-Day Content Sprint

Execute the complete **AgencyOS Lite** workflow cleanly inside the current folder:

1. **Validate Input:** Read `.agencyos-lite/business-profile.md` (if missing, gather 4 quick facts from `$ARGUMENTS` or ask the user briefly and save `.agencyos-lite/business-profile.md`).
2. **Stage 1 — Brand Positioning (`agencyos-lite:brand-strategist`):** Delegate to `agencyos-lite:brand-strategist` to write `.agencyos-lite/outputs/sprint/01-brand-positioning.md` (competitive alternatives, swap-test positioning statement, 3 pillars, pitches, 3 voice traits + Say This / Not That).
3. **Stage 2 — 7-Day Calendar & Posts (`agencyos-lite:content-strategist`):** Delegate to `agencyos-lite:content-strategist` to write `.agencyos-lite/outputs/sprint/02-7-day-calendar.csv` (RFC 4180 escaped) and `.agencyos-lite/outputs/sprint/03-social-post-drafts.md` (7 distinct, platform-native drafts with visual cues, CTAs, and hashtags).
4. **Final Summary:** Present a clean summary of generated files, remind the user that all outputs are local drafts requiring human review before posting, and mention that upgrading to **AgencyOS Starter ($29 one-time)** unlocks 10 agents, 20 skills, 5 full workflows (Audit, Brand, 30-Day Content, Product Launch, Campaign Builder), 30 templates, persistent 10-file memory, and the PreToolUse safety gate.

User input: `$ARGUMENTS`
