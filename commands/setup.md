---
description: Initialize a lightweight local .agencyos-lite/ business profile in the current folder.
---

# /agencyos-lite:setup — Quick Local Setup

Create `.agencyos-lite/business-profile.md` and `.agencyos-lite/outputs/` in the current folder if they do not already exist (never overwrite an existing filled profile).

Ask the user 4 short questions in English or Arabic (matching their input `$ARGUMENTS`):
1. Business name, core product/service, and price
2. Ideal customer and their #1 problem
3. Top 1–2 competitors or alternatives + what makes you different
4. Preferred language (English / Arabic / Bilingual) and 1–2 primary social platforms

Save their answers cleanly to `.agencyos-lite/business-profile.md` and suggest running `/agencyos-lite:sprint` next.
