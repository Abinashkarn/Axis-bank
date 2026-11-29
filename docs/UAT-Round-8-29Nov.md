---
title: "Axis CIT UAT – Round 8: analytics, billing, expenses, supervisors (29 Nov 2026)"
---

# Axis CIT UAT – Round 8 feedback for Deepak

**Date:** 29 Nov 2026 · **Site:** apiuat.trackotic.com · **Build:** main.dff6e0cd
**Scope:** everything deployed from the 27 Nov change request – Analytics, Expenses (supervisor scan), Billing (rate cards, billable km, bill runs), supervisor roles, Users – plus a quick regression of work order → duty → completion.
**Logins used:** admin@axis-bank.com (bank admin), checker@axis-bank.com, approver@axis-bank.com (email OTP), driver Sajan Pal 9910238570 (mobile OTP).

## 1. Summary

| Area | Result |
|---|---|
| Rate card (dynamic components, 3-person approval, "Try this card") | **Works** – 1 calculation bug (excess km off by one) |
| Billable duties & KM disputes | Works once km source is "Gate km first"; gate readings keyed on the WO not shown |
| Bill run draft → verified → approved → issued, auto bill number | **Works end to end** – bill AXIS-ULTIMATEMILE-2026-11-0001 issued, ₹12,683.62 |
| Bill PDF / XLSX / ZIP download | Works – PDF layout defects (see §3) |
| Analytics (7 tabs, CSV/XLSX/PDF, settings) | Built and downloads work – **today's completed duty is missing from the roll-up**, so the van is wrongly "under-performing" |
| Expenses – supervisor scan receipt (S1) | **BLOCKER** – POST /api/v1/ops/expenses returns 500, no error shown |
| Supervisor roles (chest / regional / branch / auditor) | Roles exist; User page redesign (P10) not done |
| Crew phone | Still shows "Opening odometer" and toll/parking capture (should be supervisor-side) |

**Demo data now on UAT** (keep it – it shows the billing format): vendor UltimateMile India, van UP16EP4368, rate card v1 (valid from 1 Nov), WO-20261129064848-7B8085, duty TR-20261129081107-1D109C (odometer 52000 → 52096, 3/3 stops), bill AXIS-ULTIMATEMILE-2026-11-0001 (issued).

## 2. Blockers (fix first)

**B1. Scan receipt fails – 500.** Expenses → Scan receipts → van UP16EP4368 → duty TR-20261129081107-1D109C → Toll ₹120 → Photograph receipt (JPEG). `POST /api/v1/ops/expenses` → `500 {"message":"Server Error"}`. Tested twice (first run of the day and again after the bill was issued). The screen stays silent – no toast, scanned count stays 0. Until this works, toll/parking can never reach a bill (bill shows Toll/parking ₹0).

**B2. Analytics roll-up misses the completed duty.** `GET /ops/analytics/van-performance?date_from=2026-11-29&date_to=2026-11-29` returns `duties_done 0 / planned 1`, `stops 0 / 3`, `km_odometer null`, `ontime 0 %`, score 50 **red "On-time below 80 %"** – for a duty that completed with 3/3 stops and 96 odometer km (and is already on an issued bill). Clicking **Refresh** (and the "today refreshes every 30 min" job) does not pick it up. "This month" shows 2/3 duties and 3/10 stops – same gap. Meanwhile the Reports page says Runs completed 1, on-time 100 % for the same period. The bank's first question in a demo will be "why is my van red?" – the roll-up must read completed duties the same way billing does.

## 3. Billing

**3.1 Excess km off by one.** Rate card: daily ₹1,500 incl. 80 km, slab "from 81 km" ₹20. Duty 96 km → bill shows **15 km excess** (should be 16: 81…96). Duty 109 km → 28 km (should be 29). The slab start (81) is being treated as "count from 81 exclusive"; use `km − included_km`.

**3.2 Maker clicking "Check" on a rate card → 422, silent.** The three-person rule is enforced server-side (good) but the screen shows nothing; show "You created this card – a different user must check it."

**3.3 Gate readings keyed on the WO are not shown.** Gate pass out/in 52006 → 52094 was entered against WO-20261129064848-7B8085 but the Billable duties "Gate km" column shows "—" for that duty, and with km source "Gate km first" the duty fell through to odometer. Join gate readings to the duty via the WO.

**3.4 "GPS only" km rule bills 0 km with no dispute.** With the setting on "GPS only" both November duties were billable at 0 km (GPS 0 / 22.8) and no KM dispute was raised. Any duty where the chosen source is 0 or null must be held / disputed, never billed at 0.

**3.5 Deduction decisions toggle.** Accept then Waive on the same candidate flips it silently; each decision should be logged once with a reason (the approval trail on the PDF shows ~12 repeated "deduction accepted/waived" lines from this).

**3.6 PDF layout (bill AXIS-ULTIMATEMILE-2026-11-0001).**
- Annexure "Work order" column overflows into "Gate" (WO number cut: `WO-20261117065611-65` + `23FA` in next cell).
- Deduction labels truncated: "Halt beyond allowance (TR-…) [ac" / "[waive". Put the trip number on a second line or shorten.
- **Waived deductions still print a negative amount** (−474, −250, −100, −250, −100) in the Lines table. Waived lines should show ₹0 (or be listed separately as "Waived – not deducted"); as printed, a vendor will sum the column and get a different total.
- Approval trail runs to a second page because every click is logged (see 3.5); keep one line per real decision.
- Vendor GSTIN shows a dummy 07AAAAA9999A1Z5 – make sure it comes from vendor KYC.
- Nice to have: bank logo / address block, vendor address, bank account for payment, "Amount in words", signature/QR of the issuing admin.

**3.7 OT lines.** On 17 Nov every crew member gets 5.3 h OT + 7.45 h night OT, and the custodian role is billed twice (Sameer Arora and Ranjan Bisht both on the van). Please confirm with the rate card: OT per role should follow the crew actually on the duty (3 members, not 4) and the night multiplier should apply to the night portion only.

**3.8 Small UX.** Billing sub-tabs, switches (km source radio, "mark verified") and table rows need the whole row/label clickable – clicking the text does nothing in this build; only the tiny control responds. Same on Analytics tabs.

**3.9 Works well:** rate card components all editable, "Try this card" calculator, holiday calendar and bill-number pattern settings, maker/verifier/approver separation enforced (maker cannot verify, verifier cannot approve), bill number assigned only on Issue, Dispute / Mark paid / Revise (new version) after issue, "1 duty held – closing odometer not entered" shown on the bill, PDF/XLSX per bill, "Download all (ZIP + XLSX)" by date range (export.zip 200).

## 4. Analytics

4.1 **Roll-up gap** – blocker B2 above.
4.2 **Van hours – open duty counted as 24 h.** 18 Nov duty (never closed) shows Hours worked 23.98, OT 13.98 h, Offline 1439 min. An un-closed duty should be capped at shift end and flagged "not closed", not counted as 14 h OT.
4.3 **Duty timeline** – works for today's duty; one blank-state issue: when no van/duty is picked the panel is empty – show a hint ("Pick a van or paste a duty number").
4.4 **Expenses duty picker** says "No duty in the last 3 days" before a van is chosen – show "Pick the van first".
4.5 **Works:** Per van / per vendor / per crew tables, "Why?" drawer with hard flags and points lost, 8-week trend, hourly heatmap + peak hours, deviations per van/vendor/crew/route + hot-spots, branch service hours + unplanned halts, Settings (weights, threshold 70, grace 15 min, branch cut-off 14:00, hot-spot 300 m, included hours 10) with Save/Reset, Report catalogue with last-downloaded time, CSV/XLSX/PDF on every table (all 200).

## 5. Users / supervisors

5.1 Roles exist and scoped correctly in the list (Regional supervisor · own region, checks (stage 2); Chest supervisor · own chests only; Branch · own branch only; Auditor · read-only).
5.2 **Add User is still the old dialog.** One form with a 12-entry role dropdown mixing old generic roles (Customer admin, Manager, Ops, Control room, Tenant admin, Viewer…) with the new bank roles, and a bare "Scope: All / Region / Branch" select that doesn't change with the role. This is the "not intuitive" point from the 27 Nov feedback. Build P10 from the wireframe: role cards with a one-line "what they can do", 3-step add (who → role → scope, scope options driven by the role, chest/region pickers), and the who-can-do-what table. Hide the generic roles for bank tenants.
5.3 Regions block shows "(1)" but collapsed – fine.

## 6. Crew phone

6.1 Start screen still says "Opening odometer"; per the change request the first reading is **at the vendor garage/office** and there are 4 readings (garage → chest → … → chest → garage) so positioning / run / return km split.
6.2 Phone still has toll/parking capture with photo. Receipts are scanned by the **bank supervisor at the chest** (S1); keep the phone capture only behind a tenant setting (off for Axis).
6.3 "On the way · 11400.5 km to first stop" – distance from a stale last fix; show "—" when the last fix is older than N minutes.

## 7. Regression (quick)

- Create work order: 422 "Sameer Arora is already on another open work order" is not shown in the dialog (silent). Otherwise WO create with 3 stops + suggested route works.
- Duty start → stops → complete, mobile OTP, gate pass: OK.
- Dashboard / Live tracking / Alerts: no regressions seen.

## 8. Retest checklist for Round 9

R1 Scan a toll receipt and see it on the Verification tab, then on a new bill as reimbursement. R2 Today's completed duty appears in Analytics within 30 min with correct stops/km/on-time. R3 Excess km = km − included km. R4 Gate km shown and used for a duty whose gate pass is on the WO. R5 "GPS only" with GPS 0 → dispute, not 0 km bill. R6 Waived deductions print ₹0; approval trail one line per decision. R7 PDF columns not clipped. R8 Un-closed duty capped and flagged in Van hours. R9 New Add User flow. R10 Phone: garage odometer, no toll capture for Axis.
