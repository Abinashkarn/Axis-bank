---
title: "Axis CIT UAT – Round 9: 29 Nov change request as deployed (29 Nov evening)"
---

# Axis CIT UAT – Round 9 feedback for Deepak

**Date:** 29 Nov 2026, 19:30–20:15 IST · **Site:** apiuat.trackotic.com · **Build:** backend 98d62ba · frontend 497504d
**Tested against:** Deepak's "Step-by-step workflow with logins v2" (Parts A–E) — every step was run, with the logins the doc names.
**Logins used:** admin@, approver@, checker@ (password); delhi.regional@, rohini.supervisor@, auditor@, bm.noida62@, priya@ (email OTP, DEV code); crew phone as Sajan Pal.

## 1. Summary — the 29 Nov change request is live and works end to end

| Part | Result |
|---|---|
| A · Vendor 4-step stepper with **Contract & rate card** (copy from another vendor, payment account) | **Works.** SIS Cash Services registered; rate card v1 created from the stepper, checked and approved *with* the vendor; vendor active; card "approved" with the same maker/checker/approver |
| A · Approvals for every queue, "N items need you now", action per row, admin at any stage | **Works.** Regional supervisor checked a van (stage 2), approver checked the vendor and approved the van, a third admin (Priya) approved the vendor; same-person rule enforced server-side |
| A · Vans: no device field, "Device now (from latest duty)" | **Works** |
| A · Compliance: block list is a bank setting (5 of 11), warn-vs-block explained | **Works** (two label issues, §3) |
| B · **Compliance pop-up** at Create work order, scoped to the WO | **Works** — exactly the P30 wireframe: only this van/crew/vendor, "All other documents are valid (11 checked)", reason required, Proceed disabled until ticked; WO page shows the amber override box; **movement pass prints COMPLIANCE OVERRIDES (2)** with who/when/reason and the expired papers in red |
| B · Crew phone duty (no tracker QR step on UAT — van pick + plate), gate km on the WO, auto KM dispute gate vs GPS | **Works** — gate km now shows and is used (R8 3.3 fixed) |
| C · **Reports & Analytics** merged, Reports tab first, most-used cards, search, "Figures as of", /ops/reports redirects | **Works** |
| C · **Activity log** (Users → Activity log) with logins, approvals, overrides, settings | **Works** — the override line carries the full reason |
| D · **Receipt scan** (was 500 in R8) | **Fixed** — 201, "Just scanned" with thumbnail and checks; receipt reached the bill as Parking ₹60 |
| D · **Provisional → supervisor confirm → draft → verify → approve → issue** | **Works end to end.** Provisional created with "0 of 1 confirmed" and by-chest table; rohini.supervisor confirmed from Approvals; admin created draft; checker verified; approver approved + issued **AXIS-ULTIMATEMILE-2026-11-0002** |
| D · Provisional PDF (watermark, no number, confirmation by chest) and Final tax invoice (CGST/SGST, waived at ₹0, amount in words, receipt thumbnail, one-line trail incl. supervisor, QR) | **Works** — matches P28/P29 (data gaps, §3) |
| E · Restricted logins: regional (check yes / approve 403 / billing 403), auditor (read all / write 403), branch (My Branch only), supervisor sidebar trimmed | **Works** — refusals are server-side with readable messages |
| R8 silent errors (WO 422, rate-card check) | **Fixed** — toasts show the server message |

Good build. What follows is the remaining list, mostly data-model gaps and UI consistency.

## 2. Defects (fix before the bank demo)

**D1. A resolved KM dispute does not lift the "Closing odometer not entered" hold.** TR-20261118054234-EE0699: raised a dispute, resolved it as *Another figure · 42 km* (server 200, `chosen_source: manual`), but the duty stays **held** and "Create provisional bill" still refuses ("1 duties are held"). A manually resolved km must satisfy the hold — otherwise a duty whose crew forgot the closing reading can never be billed.

**D2. Supervisor "Open" on a provisional bill goes to Billing, which refuses her role.** From Approvals the row's **Confirm** button works (nice per-duty dialog), but **Open** navigates to `/ops/billing?bill=…` → "Chest supervisors see their chests …" toast and a spinner. Open should show a read-only bill view scoped to her chest, or be hidden for supervisors.

**D3. "Waiting on you" misses users with no explicit role.** priya@ (shown as "Priya Sharma (Ops)", no role set) could approve the SIS vendor via "Review as approver", but the unified queue said "Nothing is waiting on you" and *Awaiting admin = 0* while the dossier section said *Awaiting approver = 1*. The two counters on the same page disagree; the unified one should be the truth.

**D4. Vendor list vs Approvals stage mismatch.** Right after registration the CIT Vendors row said "Registered by Axis Bank Admin · awaiting approver" while Approvals said "Submitted · awaiting checker". One source.

**D5. Dossier has no "Contract & rate card" section.** The checker checks the vendor dossier (Form as submitted, Validity, Documents, Checklist, Trail) — the rate card figures are not on it although the card is approved with the vendor. Add the section (and a checklist item "Rate card figures match the contract").

**D6. Refused actions are not logged as blocked attempts.** delhi.regional's Approve → 403 and admin's Verify (disabled in UI, and the API would refuse) do not appear in the Activity log; the "Blocked attempts" card stays 0. Log every 403 with user, action, item.

**D7. Deduction decision duplicates.** Clicking Waive twice on the same candidate (while the other candidate's reason box was empty) produced two "Waived" lines for Crew shortfall on the bill page. One decision per candidate; the second click should replace, not append (R8 3.5 still open).

**D8. Receipt scanned after the duty is already billed has no path.** The ₹120 toll scanned against the 29 Nov duty that was on bill …-0001 was verified but is not on …-0002 and cannot be billed anywhere. Either block scanning against a billed duty with a message, or carry it as a "supplementary" line on the next bill.

**D9. Stale work orders never expire.** The 18 Nov WO (assigned, never started) locked both custodians for 11 days — every new WO failed with "already on another open work order". Auto-cancel assigned WOs at the end of their day (or make the pop-up say which WO holds the crew with a Cancel link).

**D10. Crew form refuses a past licence date** ("Licence has expired — cannot start duty", Save disabled). The bank must be able to record reality; save it and let Compliance flag it.

## 3. Smaller items

- Compliance page: "Expired right now" box listed only the PUC, not the fitness (both expired); table badge says "Expired · blocked" for papers that are only *warned* → "Expired · warned".
- Create work order: the compliance pop-up appears **before** the server validates crew/van (422 "already on another WO" came after the user had ticked and typed the reason). Validate first, then compliance.
- Bill PDF: "Bank a/c: not on file – add under CIT Vendors" and "Place of supply: –" for UltimateMile — the vendor page needs the Contract tab (P24 fields) for existing vendors; the final bill should not print "not on file".
- Provisional PDF: "Deduction candidates (not yet decided) −350" is shown as a negative in the summary although not deducted from the total — show it as a note, not a line.
- Crew phone: still "Opening odometer" (not garage/office, R8 6.1); "On the way · 11384.5 km" from a stale fix (R8 6.3); the spec's "scan the tracker QR first" is not on UAT — the phone offers "Select your van / Scan van QR" (acceptable if the plate step stays).
- Approvals page shows two sets of KPI cards (unified at top, dossier section below) — drop the second set once D3 is fixed.
- Excess km slab text in the stepper says "81 to ∞ at ₹20" — confirm the R8 off-by-one (96 km → 16 km, not 15) is fixed in the engine; today's bill had no excess so it is untested.

## 4. Data created today (keep for the demo)

Vendor **SIS Cash Services** (active, rate card v1 ₹1,200/day, contract 1 Dec 2026–30 Nov 2029) · van **TEST-DL01-OKH1** approved · WO-20261129143202-11C610 with 2 compliance overrides and pass **MA-2026-11-29-0001** · duty TR-20261129143300-855A8A (gate 54 / odometer 58 / GPS 0, dispute resolved) · receipts: toll ₹120 (29 Nov duty, orphaned — D8), parking ₹60 · bill **AXIS-ULTIMATEMILE-2026-11-0002** issued ₹1,830 (provisional → confirmed by Rohini → draft → verified → approved → issued). UP16EP4368 now has PUC/fitness expired on purpose — renew them in Compliance after the demo.

## 5. Retest for Round 10

R1 Resolve a dispute with "Another figure" → duty becomes billable. R2 Supervisor "Open" on a provisional bill shows her chest's view. R3 Unified "Waiting on you" equals the dossier counter for every login (incl. no-role admins). R4 Vendor dossier shows Contract & rate card. R5 403s appear in Activity log / Blocked attempts. R6 Second Waive on the same candidate does not add a line. R7 Receipt against a billed duty → message or supplementary line. R8 Assigned WO auto-cancels at day end. R9 Save a crew member with an expired licence. R10 Final PDF prints bank account and place of supply for a vendor whose Contract tab is filled.
