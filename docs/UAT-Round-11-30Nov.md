---
title: "Axis CIT UAT – Round 11: Round 10 retest (30 Nov, 05:30)"
---

# Axis CIT UAT – Round 11 (retest of Round 10)

**Date:** 30 Nov 2026, 05:25–05:35 IST · apiuat.trackotic.com · logins admin@, approver@, priya@, delhi.regional@.

| # | Item | Result |
|---|---|---|
| N1 | Un-closed (auto-closed) duty billed as 24 h OT | **Not fixed.** After Recompute, Van hours for 18 Nov shows **21.2 h worked · OT 11.2 h** (Reported 00:00 · Released 21:12) — the duty actually started 11:12 IST and was auto-closed next morning. The 19 Nov spill-over row is gone (good), but the day itself is still priced as a 21 h shift. Expected: hours = last stop / last fix − start, capped at the shift (10 h), no night multiplier, flagged "auto-closed · hours estimated" on Van hours and on the bill. Issued bill …-0003 is immutable (correct) — fix the engine; retest needs a fresh duty left open for 24 h |
| N2 | Amount in words | **Fixed** — "Rupees six thousand six hundred and paise fifty-six only" |
| R3 | "Waiting on you" for a no-role admin | **Fixed** — Priya saw "1 item need you now · Approve", Awaiting admin = 1 (new test vendor CMS Info Systems (test) approved by her) |
| R6 | Bill page: one line per deduction decision | **Fixed** — only the last decision shows |
| R8 | Stale assigned WO auto-cancelled | **Inconclusive** — created WO-20261129235816-E6F79D dated 29 Nov at 05:28 on 30 Nov; still *Assigned* 6 min later. The form also accepted a past date. Leave it on UAT and check whether the sweep cancels it today; it is holding Sajan / Sameer / Gunman1 meanwhile |
| R5 nit | Regional dashboard logs a blocked GET | **Still open** — her dashboard still calls `ops/telemetry/dashboard?hours=24` → 403 on every login |
| R4 nit | Rate card as raw JSON on the dossier | **Fixed** — readable one-liners per component |
| — | Compliance pop-up | Now lists the driver's expired licence as well as the van's PUC / fitness (3 overrides) ✓ |

**Question for Deepak:** the dossier prints "Excess km: above 81 km ₹20/km" — the slab was entered as *from 81*, which means km 81 onwards; confirm the engine bills 96 km as 16 excess km (R8 3.1), not 15. No bill tonight had excess km to prove it.

**Retest for Round 12:** N1 (needs a duty left open overnight — start one on the crew phone and do not end it) · R8 (is E6F79D cancelled by evening?) · R5 nit.
