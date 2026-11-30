---
title: "Axis CIT – Change request 29 Nov: admin approvals, screen review, vendor contract at onboarding, provisional bill, Reports + Analytics merge"
---

# Axis CIT – Change request 29 Nov

**Site:** apiuat.trackotic.com · build main.dff6e0cd · tested as admin@axis-bank.com
**Companion files:** "Axis CIT – Screen review (29 Nov)" (36 portal screenshots with notes), "Axis CIT UAT – Round 8" (defects).
**Supersedes nothing** – this adds to the 27 Nov change request. Where the two differ, this document wins.

## 0. Two corrections to the Round 8 report

- **Analytics roll-up (B2):** it is not missing the completed duty – it lags. Thirty minutes after the duty closed the figures were right (3/3 duties, 6/10 stops, 205 km). Downgrade to: show "as of HH:MM" next to the figures and make **Refresh** actually recompute today (the Settings tab already has "Recompute 2026-11-01 → 2026-11-29"; put that behind the Refresh button).
- **Crew-phone receipt capture (6.2):** the tenant switch exists (Expenses → Settings → "Crew may photograph receipts on the crew phone") and is ON. Turn it **OFF for Axis** by default; supervisor scans.

## 1. Admin login sees and can act on every approval

**Ask:** the bank admin is the admin – from one login he must see everything pending anywhere in the system, who it is waiting on, and be able to act; and every action must be in a user log.

**Build:**

1.1 **One Approvals page for all queues.** Today Approvals shows only vendor / van / crew dossiers. Bills, rate cards, KM disputes, receipts (expenses), deduction decisions and user changes each have their own queue inside their own page. Add them all to Approvals as sections, each with a count and a "waiting on" role:

| Queue | Stage 1 (maker) | Stage 2 (checker) | Stage 3 (approver) | Today lives in |
|---|---|---|---|---|
| Vendor / van / crew dossier | bank op or vendor link | bank operator | bank admin | Approvals |
| Rate card | bank op | checker | bank admin | Billing → Rate cards |
| Bill run | bank op | checker (verify) | bank admin (approve, issue) | Billing → Bill runs |
| KM dispute | – | supervisor / op resolves | – | Billing → Billable duties |
| Receipt (toll/parking) | chest supervisor scans | supervisor marks verified | – | Expenses → Verification |
| Provisional bill (new, §4) | system | chest supervisor confirms | – | – |
| User add / role change | admin | – | – | Users |

Top of the page: cards **Awaiting ops checker · Awaiting supervisor · Awaiting admin · Over SLA · Done this month**. Filter chips by queue type. Each row says *what · vendor · waiting on whom · since when · Open*. "Open" goes to the existing detail (dossier, bill, rate card) – no new detail screens.

1.2 **Admin can act at any stage.** The three-person rule stays, but it is a rule about *different people*, not about roles: the admin may check an item he did not make, and approve an item he did not check. The server already blocks "same person twice" (422 on rate card) – keep that, surface the message. If the bank wants a hard "admin only approves" rule, make it a tenant setting (default: admin may act at any stage).

1.3 **User activity log (Users → Activity).** Every approval, rejection, send-back, bill action, rate-card change, settings change and login, as one table: *when · who · role · action · item · from → to · reason · IP*. Filter by user, action, date. Export CSV/XLSX. This is the same data the bill PDF prints as "Approval trail" – one store, two views.

1.4 **Bell icon = pending-for-me.** The bell today shows alerts (duty not started, halt). Add a second tab in the bell: "Waiting on you (n)" listing the approvals the logged-in user can act on. Supervisors see their receipts and provisional bills; checker sees stage-2 items; admin sees stage-3.

## 2. Screen review – making the portal intuitive

All 36 screens are in the screen-review pack. Patterns that repeat across the portal, then page-by-page notes.

**2.1 Portal-wide**

- **Sidebar has 18 items with no grouping.** Group them: *Operations* (Dashboard, Work Orders, Duties, Live Tracking, Alerts) · *Master data* (CIT Vendors, Vans, Crew, Locations, Inventory, Compliance) · *Money* (Expenses, Billing) · *Insight* (Reports & Analytics) · *Admin* (Approvals, Users). Collapsible groups, remember state.
- **Every page opens with 4–5 KPI cards, then a filter row, then a table** – consistent, good. But the cards are not clickable; make each card a filter (click "Pending approval 1" → list filtered).
- **Clickable targets are too small.** Tabs, radio labels, switches and table rows only respond on the control itself (Round 8 §3.8). Whole row / whole label clickable, cursor pointer, hover highlight.
- **Every action that can fail must show why** – rate-card Check 422, WO create 422, receipt POST 500 were all silent. One toast component, used everywhere.
- **Dialogs are long forms** (Register vendor ≈ 40 fields, Add van ≈ 25, Add crew ≈ 20, Create WO). Convert each to a stepper with 3–4 steps, progress at top, Save-draft, and "What is still missing" summary before Submit. Same pattern as the vendor task-link screens (L0/L1/L2) already built for mobile.
- **Dates/time:** show IST everywhere with the zone once in the footer; avoid "1:08:44 AM" seconds in lists.
- **Empty states** say "No bills yet." / "No duty in the last 3 days" – add the next action ("Create a draft for October →", "Pick the van first").
- **Help text under the page title** is 2–3 lines of policy prose on every page (Billing, Approvals, Expenses, Compliance). Move to an (i) icon; keep the title line clean.

**2.3 Device is not fixed to a van — take "Device" out of Add van**

The tracker travels with the duty, not with the vehicle: the crew scans the device QR at duty start (D1) and then confirms the van plate (D3), so every duty records which device was in which van. Therefore:

- **Add van = registration + KYC only** (RC, insurance, PUC, fitness, permit, make / model / year, vendor, home chest). Remove the "Device · Assign later" field and the "no unassigned devices" text.
- **Vans list, Van Health, van page:** the "Device" column becomes **"Device now"** = device scanned on the latest duty, with that duty's date/time; blank when the van is not on duty. Never editable by hand.
- **Inventory** remains the device stock: custody = *with vendor X / at chest Y / spare / faulty*. "Reassign" changes custody only; it never maps a device to a van.
- **Safeguard at duty start:** if the scanned device is marked faulty, or in custody of a different vendor than the van's, the crew phone shows a warning and the duty is flagged ("device from another vendor") in Duties and Analytics.
- **Billing / analytics** already key on the duty, so nothing changes there; GPS km for a duty always comes from the device scanned on that duty.
- Wireframes: P3 Vans (column rename), Add van dialog (field removed), D1/D3 unchanged.

**2.4 Compliance pop-up at duty assignment — warn and "Still proceed", not a silent block**

Today an expired PUC / fitness / DL blocks the van or crew from a run with no way past it. Change: at the last step of Create work order (and again on the crew phone at duty start if anything expired in between) a **compliance pop-up** lists only the expired or expiring (≤ 14 days) documents of the van, the crew members and the CIT vendor **on that work order** — not the whole Compliance page; valid documents are summarised in one line — number, validity, status — with a **Still proceed** tick per item and one required reason.

- **Hard-block** (cannot be overridden; tenant setting per document type) — defaults: vehicle insurance, CIT insurance, arms licence, PSARA. Everything else (PUC, fitness, permit, DL, police verification, guard card, agreement within grace) is **warn + override**.
- The pop-up appears whenever **one or more** items are expired / expiring — one lapsed PUC alone gets the same pop-up, the same tick, reason, log line, pass line and renewal link ("Proceed with 1 override"). No threshold. Nothing expired → no pop-up.
- Override by bank ops or admin only (not by the vendor link, not by the crew).
- What an override leaves behind: activity-log line (who, document, reason) · red "RUNNING WITH n OVERRIDES" line on the movement pass and the duty record · renewal task link to the vendor for each item · Compliance page counter "runs on override this month" · Analytics "docs" flag on the van / crew · optional bill deduction "document lapse ₹/duty" (rate card component, off by default).
- Wireframe P30.

**2.2 Page-by-page**

| # | Screen | Keep | Change |
|---|---|---|---|
| 01 | Dashboard | 10 KPI cards, open alerts, vans now | Cards → clickable; "Pending bills" card should link to Billing; map should default to vans, not an empty Noida tile |
| 02 | Approvals | Three-person explanation, SLA card | Becomes the all-queues page (§1.1); move "Task links sent" to CIT Vendors |
| 03 | Locations | Codes, geofence column | Type filter chips (Chest/Branch/ATM) instead of a select; map toggle |
| 04 | CIT Vendors | Contract till, regions | Add **Rate card** column + "Contract terms" step at registration (§3); vendor row → opens vendor page with tabs Profile · Contract & rate card · Vans · Crew · Bills · Documents |
| 05 | Vans | KM today/month | "Device" → **"Device now"** from the latest duty (read-only, with time); "Pending approval" chip → link to the dossier |
| 06 | Crew | KYC/licence columns | Role chips as filter; expiring-licence highlight in row |
| 07 | Inventory | Reassign | Fine. Merge into Vans as a tab ("Trackers") – one less sidebar item |
| 08 | Compliance | 90-day view, Renew / Remind vendor | Fine. Could live as a tab under CIT Vendors |
| 09 | Work Orders | Status cards, URGENT/HEAVY tags | Row → opens WO detail; show assigned van + driver in the list; 422 error visible in dialog |
| 10 | Duties | GPS vs odometer diff, 6 tabs | Diff shown in red with no explanation – add tooltip "odometer 96 vs GPS 0: tracker offline"; link to KM dispute |
| 11 | Live Tracking | Status chips, legend | Map should fit to all vans on load; left list shows "Not on duty · seen 18:00" – good |
| 12 | Van Health | Card per device | Show vendor + last duty in the card; "Polling" button looks disabled |
| 13 | Alerts | Acknowledge / Resolve | Group by van; add "waiting on you" filter |
| 14 | Reports | KM reconciliation with invoice KM entry | Merged into Analytics (§5) |
| 15 | Users | Role chips with scope text | P10 redesign (role cards, 3-step add, who-can-do-what); + Activity log tab (§1.3) |
| 16 | Billing · Bill runs | Status chain, Download all ZIP | Add **Provisional** stage (§4); "No number yet" → "Draft"; period picker defaults to last month |
| 17 | Billing · Rate cards | Versions, maker/checker/approver | Show components inline (daily ₹, incl km, excess ₹/km, OT) not just names; link from vendor page |
| 18 | Billing · Billable duties | Hold reasons, dispute text | Gate km column empty (R8 3.3); add "Raise dispute" button on row |
| 19 | Billing · Settings | Km-source radio, bill number pattern, holidays | Fine; whole label clickable |
| 20–26 | Analytics tabs | Everything works, downloads on each table | "as of" time; Van-performance table is 30 columns – freeze first 3 columns and default to a 10-column view with "More columns"; Why? drawer good |
| 27 | Expenses · Scan | Van · vendor · duty header, big photo button | Fix 500; after save show thumbnail + "Scanned 1 of n"; count field first |
| 28 | Expenses · Verification | Status counts | Add thumbnails in rows; one-click Verify / Reject with reason |
| 29 | Expenses · Settings | Caps, crew-phone switch | Default crew switch OFF for Axis; toll plaza list → import CSV |
| 30 | Register vendor dialog | Complete KYC | Stepper: Company → Contract & rate card → Services & documents → Contacts (§3) |
| 31 | Create WO dialog | Crew pickers, "New chest/branch" inline | Stepper: When & vendor → Van & crew → Stops (with map) → Review |
| 32 | Add van | KYC + device | Stepper; "Assign later" default explained |
| 33 | Add crew | Role-driven fields | Stepper; Aadhaar masked after entry |
| 34 | Add user | – | Replace with P10 flow |
| 35 | Approval dossier | Maker/checker/approver pills, Print A4 | Good – reuse this layout for bill and rate-card approvals |
| 36 | Bill detail | Totals strip, hold list, lines | Add Provisional banner + supervisor confirmations (§4); PDF layout fixes (R8 3.6) |

## 3. Vendor contract and monthly billing terms entered at onboarding

**Ask:** when a CIT vendor is onboarded the negotiated terms ("handshake") – monthly billing basis, ₹/day, included km, ₹/excess km, OT – should be captured then, not later in Billing.

**Build:**

3.1 Register vendor → new step **Contract & rate card** (after Company, before Documents): contract number, valid from/till, billing basis (Per km / Per trip / Fixed monthly + km – already there), then the same component grid as Billing → Rate cards (daily rate, included km, included hours, excess-km slabs, van OT, crew OT per role, night/holiday multipliers, toll cap, deductions, GST). Every figure blank by default – nothing fixed.

3.2 Saving the vendor creates **rate card v1** for that vendor with *valid from = contract from*, status **draft**, and it rides along the vendor's approval: when the checker checks the vendor dossier he is also checking the card; the admin's approval approves both. Dossier gets a "Contract & rate card" section (the Form-as-submitted layout already used).

3.3 Vendor page (row click) gets a **Contract & rate card** tab: current card, versions, "New version from" date, and the "Try this card" calculator. Billing → Rate cards stays as the cross-vendor list.

3.4 Vendor task link (vendor-side onboarding) does **not** show the rate card – the bank enters the negotiated terms; the vendor sees them only on the issued bill.

3.5 Validation: a vendor cannot be set **active** without an approved rate card; a work order cannot be created for a vendor whose card has lapsed (contract till < today) – message "Contract expired 17 Nov – renew under CIT Vendors".

## 4. Provisional bill → supervisor approval → final bill

**Ask:** the bill should first be provisional, confirmed by the supervisor(s), and only then become the final bill.

**Build – bill statuses become:**

`provisional → confirmed (supervisors) → draft → verified (checker) → approved (admin) → issued`

4.1 **Provisional bill is generated by the system**, not by a person: on the 1st of each month (and on demand via "Preview") for every vendor with completed duties in the period. It carries the same lines as today's draft, marked **PROVISIONAL – not for payment** on screen and on its PDF, with no bill number.

4.2 **Supervisor confirmation.** The provisional bill is split by chest. Each chest supervisor gets it in Approvals ("Waiting on you") and on the bell. He sees only his chest's duties: date · van · stops · km (gate/odometer/GPS) · hours · toll/parking receipts · deduction candidates. Per duty he ticks **Confirm** or **Dispute (reason)**. Disputed duties go to Billable duties & KM disputes as today. When every chest for the vendor is confirmed, the bill moves to **confirmed** and the bank operator can "Create draft" from it (today's flow continues unchanged from draft). A regional supervisor can confirm on behalf of all chests in his region.

4.3 **Vendor copy (optional, tenant setting).** On "confirmed", e-mail the provisional PDF to the vendor's billing e-mail (already captured at registration) with a 3-day window to raise a dispute through a task link – same mechanism as onboarding links. Default OFF until the bank asks.

4.4 **Bill PDF** shows the stage in the header (PROVISIONAL / DRAFT / FINAL) and, for final bills, the supervisor confirmations in the approval trail (one line per chest: "Confirmed – Rohini chest – Rohini Chest Supervisor – 30 Nov 09:12").

4.5 **Reports:** "Provisional vs final" per vendor per month – lines removed/held/disputed between the two, with ₹ impact. This is the figure the bank's audit will ask for.

## 5. Merge Reports into Analytics ("Reports & Analytics")

**Ask:** Axis asked for analytics and reports; two sidebar entries confuse. Merge unless it causes a problem.

**No problem merging** – Reports today is three things, all of which already have a home in Analytics or Billing:

| Reports today | Goes to |
|---|---|
| KPI cards (runs, km, halts, on-time) | Analytics header cards (same figures, one source – today they disagree: Reports said on-time 100 %, Analytics 0 %) |
| "Reports" list (Daily KM & Route Audit CSV/XLSX) | Analytics → Settings & downloads → Report catalogue (already lists 14 reports with last-downloaded time) |
| Compliance PDF | Report catalogue |
| KM reconciliation (invoice km typed by the bank) | Billing → Billable duties & KM disputes – the gate/odometer/GPS figures are already there; invoice km is now the bill itself, so this tab is obsolete once bills are issued from the portal |

**Build:** one sidebar item **Reports & Analytics** = the current Analytics page with the "Settings & downloads" tab renamed **Reports (download / schedule)** and moved to first position, so a bank user who only wants a file sees the catalogue first. Every table keeps its CSV/XLSX/PDF. Keep the /ops/reports URL as a redirect.

## 6. Build order

1. Receipt 500 + silent errors (R8 blockers) – nothing else is demonstrable without them.
2. §5 merge + "as of" time (small).
3. §1 Approvals-for-all-queues + activity log + bell "waiting on you".
4. §4 Provisional → supervisor confirm → draft.
5. §3 Contract & rate card at vendor onboarding.
6. §2 screen changes – sidebar groups, clickable rows/cards, steppers (vendor, WO, van, crew), P10 users.

## 7. Questions for the bank

1. May the admin act at stage 2 and stage 3 of the same item (different people rule satisfied by maker ≠ admin), or must stage 2 always be an operator?
2. Who confirms a provisional bill when a chest has no supervisor user – the regional supervisor, or the ops checker?
3. Should the vendor receive the provisional bill (4.3)? If yes, how many days to dispute?
4. Is the rate card per vendor, or per vendor per region (Delhi NCR vs Maharashtra could carry different ₹/day)?

## 8. Acceptance tests

A1 Admin login → Approvals shows every queue with counts; opening a bill from there lands on bill detail.
A2 Admin verifies a bill made by an operator, then approves it – allowed; admin verifying a bill he created – blocked with message.
A3 Users → Activity shows the A2 actions with user, role, item, reason.
A4 Register a vendor with daily ₹1,200 / 80 km / ₹18 excess → rate card v1 draft created, approved with the vendor, visible on the vendor's Contract tab and in Billing → Rate cards.
A5 1st of month → provisional bill exists per vendor; chest supervisor confirms his duties; bill becomes confirmed; operator creates draft; chain continues to issued; PDF trail shows the supervisor line.
A6 Supervisor disputes one duty → it is held, bill total excludes it, dispute appears in Billable duties.
A7 Sidebar shows "Reports & Analytics" only; /ops/reports redirects; Report catalogue is the first tab; header cards equal the Van-performance totals.
A8 Clicking a KPI card filters the list below; clicking anywhere on a table row opens it.
A10 Create a WO for a van with expired PUC and a driver with expired DL → pop-up lists both; Proceed without a reason is blocked; with reason → WO created, movement pass shows the override line, activity log has two lines, vendor receives two renewal links; same WO with expired vehicle insurance → cannot proceed.
A9 Add van has no device field; after a duty starts, Vans shows "Device now = TRK-… · since 08:11"; a van with no duty today shows blank.

## 9. Wireframes (29–30 Nov, portal.html P23–P32 · design canvas v55)

All five show the proposed grouped sidebar (Operations · Master data · Money · Insight · Admin).

### P23 · Approvals — every queue, admin acts at any stage, "Waiting on you"
![P23](wf/wf-P23-ApprovalsAll.jpg)

### P24 · Register vendor stepper — Contract & rate card at onboarding
![P24](wf/wf-P24-VendorContract.jpg)

### P25 · Provisional bill → supervisor confirmation → final
![P25](wf/wf-P25-Provisional.jpg)

### P26 · Reports & Analytics merged — catalogue first, "as of" time
![P26](wf/wf-P26-ReportsAnalytics.jpg)

### P27 · Users · Activity log
![P27](wf/wf-P27-Activity.jpg)

### P28 · Provisional bill — printable A4 (watermark, no number, confirmation status by chest)
![P28](wf/wf-P28-ProvisionalPDF.jpg)

### P29 · Final bill — printable A4 tax invoice (parties, GSTIN, lines with GST, waived deductions at ₹0, amount in words, annexures, trail with supervisor lines, QR)
![P29](wf/wf-P29-FinalBill.jpg)

## 10. UX self-review of P23–P29 (what I changed after looking at them)

| Screen | Problem I saw | Change made |
|---|---|---|
| P23 Approvals | "Open" on every row — the user still had to click in to find out what to do | A **"5 items need you now"** strip with the three most urgent actions as buttons; one **action button per row** (Approve / Check / Verify / Resolve / Remind); rows I can act on first, others greyed; "Only items I can act on" ticked by default |
| P24 Vendor contract | 30 blank boxes with no context; typing the same card for every vendor | **"Copy terms from another vendor"** and **"Use Axis standard template"**; one-line plain-language helper under each component; progress bar; **sticky bottom bar** with Back / Continue, "draft saved", and what is still missing |
| P25 Provisional | Bank and supervisor views mixed on one page; no sense of progress | **Bank view / Supervisor view** switch; **32 of 48 confirmed** progress bar in the banner; "Next: Noida + Faridabad confirm → ops creates draft"; big green **Confirm ticked duties**; **Print provisional** and **Remind 2 chests** buttons |
| P26 Reports & Analytics | 14-row catalogue; the three reports people actually want were buried | **Most-used** cards (Vendor bills · Van performance · Daily KM audit) with one-click XLSX / PDF; search box over the catalogue |
| P27 Activity log | Dropdown filters only | Quick chips (Approvals · Bills · Blocked attempts · Settings · Logins · Crew phone) |
| P28 / P29 bills | Current PDF: clipped columns, waived deductions printed negative, trail noise, no parties block | Fixed-width A4 layout; parties with GSTIN and payment account; **waived at ₹0** in their own table; amount in words; held duties named; receipt thumbnails; **one line per decision** incl. supervisor confirmations; QR verify; Print / PDF / XLSX / e-mail bar on top |
| All | 18-item flat sidebar | Grouped: Operations · Master data · Money · Insight · Admin |

### P30 · Compliance pop-up at duty assignment
![P30](wf/wf-P30-ComplianceCheck.jpg)

## 11. 30 Nov additions — sidebar names, alert colouring, rotation

**11.1 Sidebar labels.** *Van Health* → **Device Health** · *Money* → **Finance** · *Locations* → **Currency chests & branches** (holds chests, branches and ATMs). Applied on every wireframe P23–P32.

**11.2 Alerts colouring (proposal, P32).** One style for every open alert: **yellow box (#fef3c7), red title (#b91c1c, contrast 6.3:1), red 6 px left bar, red count badge** in the sidebar and the bell; body text dark. **Critical** alerts (PANIC, device offline during a duty, route deviation beyond the corridor — which types are critical is an Alert rule) are **solid red with white text and pulse until acknowledged**. Resolved = grey. Same styling on the Alerts page, dashboard panel, bell dropdown, Live Tracking tooltips and the crew phone banner. Not red text on red, not yellow text.

**11.3 Rotation — suggested van and crew at assignment (P31).** On Create work order step 2 and on Reassign, vans and crew are listed in **suggested order: least work this month first** (rule is a tenant setting: least duties / least km / best score / manual), so each CIT vendor's vans and crew share the load. Each row shows work this month (bar), performance score, papers status and "why this order"; not-eligible rows (papers not on file, already on an open work order, crew below the 8 h rest minimum, no licence for the role) are greyed with the reason. The bank can pick any eligible row; a manual choice is logged with a reason. Analytics → Van performance gets a **Rotation** column (duties this month vs vendor average, "Under-used" / "Over-used") and a **Vendor fairness** report (duties per van and per crew member per month, spread).
*Reading of the ask:* "under-performed van should be priority" is taken as **under-used** vans first, with the score shown so a weak van is visible. If the bank instead wants low-score vans to receive work first, flip the rule to "Lowest score first" — the setting exists.

**Acceptance:** A11 sidebar shows the three new labels · A12 an open warning alert is yellow with a red title, a PANIC alert is solid red and pulses until acknowledged · A13 Create WO step 2 lists the van with the fewest duties this month first and greys a van with no papers on file · A14 picking a non-suggested van logs "manual choice" with the reason · A15 Analytics Van performance has the Rotation column.

### P31 · Create work order · Van & crew suggested by rotation
![P31](wf/wf-P31-Rotation.jpg)

### P32 · Alerts · proposed colouring
![P32](wf/wf-P32-AlertStyle.jpg)
