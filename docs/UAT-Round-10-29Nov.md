---
title: "Axis CIT UAT – Round 10: Round 9 retest (29 Nov, 22:15)"
---

# Axis CIT UAT – Round 10 (retest of Round 9 defects)

**Date:** 29 Nov 2026, 22:15–22:35 IST · **Site:** apiuat.trackotic.com · logins admin@, checker@, approver@, delhi.regional@, rohini.supervisor@, crew phone not needed.

## 1. Retest results

| # | Round 9 item | Result |
|---|---|---|
| R1 | Dispute resolved with "Another figure" → duty billable | **Fixed** — 18 Nov duty shows "42 manual · yes"; provisional bill picked it up |
| R2 | Supervisor "Open" on a provisional bill landed on Billing (refused) | **Fixed** — supervisor sees only **Confirm**; the confirm dialog works |
| R3 | "Waiting on you" misses no-role admins; two counters disagree | **Not retestable tonight** — no stage-3 item was pending; retest when one is |
| R4 | Vendor dossier has no Contract & rate card | **Fixed** — section present + checklist item "Rate card figures match the signed contract". Nit: components print as raw JSON (`rates: {"driver":100,…}`) — format like the Rate cards tab one-liner |
| R5 | 403s not in Activity log | **Fixed** — "blocked · refused" rows with the path; Blocked attempts = 4. Nit: a regional supervisor's own dashboard load logs a blocked `GET ops/telemetry/dashboard` — the page she is allowed to see calls an endpoint she is not; fix the call, or the log will fill with noise |
| R6 | Second Waive on the same candidate adds a line | **Still open on the bill page** (two lines "waive 1", "waive 2"); the **PDF is correct** (only the last decision). Make the page match the PDF |
| R7 | Receipt against an already-billed duty orphaned | **Fixed** — appears on the next bill as *Toll (supplementary)* with the note "Duty … was billed on …-0001 – receipt verified later" |
| R8 | Assigned work orders never expire | **Not retestable tonight** (no stale WO); verify tomorrow that yesterday's assigned WO is auto-cancelled |
| R9 | Crew form refuses an expired licence date | **Fixed** — saved (200) |
| R10 | Final PDF "Bank a/c: not on file", "Place of supply: –" | **Fixed** — vendor page → Contract & rate card → *Edit contract & payment account* (opens the stepper at step 2); PDF prints "HDFC Bank ****4471 \| IFSC HDFC0000123" and "Delhi (07)" |

Bill issued tonight: **AXIS-ULTIMATEMILE-2026-11-0003** (provisional → Rohini confirmed → draft → verified → approved → issued).

## 2. New — must fix before the bank sees a bill

**N1. An un-closed duty is billed as 24 h of overtime.** The 18 Nov duty (crew never pressed End; auto-closed after 24 h) produced: Daily rate ₹1,500 + **Van OT 14.28 h ₹2,142 + driver OT 6.5 h ₹650 + driver night OT 8 h ₹1,200** = ₹5,492 service for a 42 km day — and the KPI strip says **Van-days 2** for one duty. Rule: when a duty is auto-closed, hours = last stop (or last GPS fix) minus start, capped at the shift; no night multiplier; flagged "auto-closed — hours estimated" on the bill and in Van hours (same as R8 4.2). This alone would have overpaid the vendor ₹4,000 on a ₹1,500 day.

**N2. Amount in words** reads "Rupees six thousand six hundred and fifty-six paise only" for ₹6,600.56 — should be "Rupees six thousand six hundred and paise fifty-six only".

## 3. Data on UAT

Three November bills issued for UltimateMile (…-0001 ₹12,683.62, …-0002 ₹1,830, …-0003 ₹6,600.56). Sajan Pal's licence is now expired on purpose (R9) and UP16EP4368's PUC/fitness are expired — set them back before the bank demo, or keep them to show the compliance pop-up.

## 4. Retest for Round 11

N1 auto-closed duty hours · N2 amount in words · R3 waiting-on-you for a no-role admin with a pending stage-3 item · R6 bill page shows one line per candidate · R8 stale assigned WO auto-cancelled next morning · R5 nit (no blocked row from the regional dashboard) · R4 nit (rate card formatting on the dossier).
