---
title: "Axis CIT — Change request 27 Nov: analytics, portal billing (toll & parking actuals), supervisor logins"
subtitle: "For Deepak · from the Axis Bank review meeting, 27 Nov 2026 · builds on the 14 Nov change request and the route/deviation scope (straight legs, no map API)"
---

**What the bank asked for, in one line each:** (1) analytics — van-wise performance with under-performers called out, hour-of-day views, route deviation; (2) all vendor billing generated from the portal and nowhere else, with toll and parking captured as actuals (amount + scanned receipt) and passed through on the bill; (3) supervisor logins.

Everything below is computed from data we already store (duties, fixes, stops, halts, deviations, odometer and gate readings, documents). No new device work, no map API.

# 1. Analytics

## 1.1 Van performance (the main ask)

One row per van per period (day / week / month, filter by vendor, chest, region). Metrics, all from existing tables:

| Metric | Source | Note |
|---|---|---|
| Duties done / planned | duties, work_orders | planned = WOs assigned to the van that day |
| Stops served / planned, **on-time %** | run_stops (arrived vs window_to) | on-time = arrived ≤ window or ≤ ETA + `ontime_grace_min` (15) |
| Km (GPS), km (odometer), km (gate), **gap %** | duties | gap rule = tenant `km_tolerance` (max 3 km / 5 %) |
| Avg km per duty, km per stop | derived | |
| **Van hours worked** per day — duty hours (first duty start → last duty end, minus gaps between duties), moving hours, idle/halted hours, offline minutes; **hours vs included hours** on the rate card (e.g. 10 h) and **van OT hours** beyond | duties (phone start/end), device state log | this is the "time / hour the van has worked" figure; shown per day, per week, per month, per van and per vendor |
| Utilisation % | derived | moving ÷ duty hours |
| Unplanned halts (count, minutes) | halts | |
| Route deviations (count, max off-corridor m, minutes) | route_deviation events | only duties with route_mode ≠ none |
| Out-of-order stops | stop_out_of_order | |
| Device offline minutes during duty, low-battery events | alerts | |
| Crew shortfalls (duties started below standard crew) | duty crew_warning | |
| Document status (van papers expired / expiring) | documents | |
| Toll + parking claimed (₹, count) | expenses (§2) | |
| **Included-km utilisation** (km used of the daily 80), days under / over the slab | duties × rate card | the bank's main cost question: are they paying ₹1,500 for 30 km days? |
| **Excess km cost** (₹), **OT hours and cost** per role, **cost per km, cost per stop, cost per duty** | bill lines | from the rate card, so "cost" analytics are exact, not estimated |
| **Projected month-end bill** per vendor (run-rate) | bill lines to date | shown on the billing dashboard |

**Performance score (0–100)** per van per period, so the bank gets one number and a ranking:

```
score = 30 × on-time%  + 20 × utilisation%  + 15 × (1 − unplanned-halt-min / duty-min)
      + 15 × (1 − deviation-min / duty-min) + 10 × (1 − km-gap%)  + 10 × doc-ok (1/0)
```
Weights are a tenant setting (`perf_weights`), shown next to the score so the bank can tune them.

**Under-performed** = score < `perf_threshold` (default 70) **or** any hard flag: on-time < 80 %, > 2 unplanned halts > 20 min in a week, any deviation > 2 km, km gap > tolerance on > 20 % of duties, duty started with expired papers. Under-performers show red in the list, on the dashboard tile "Vans under-performing this week · n", and in a weekly email/CSV to the bank supervisor.

Screens: **Reports → Van performance** (table, sortable, red/amber/green, score column, "Why?" drawer listing the metrics that pulled the score down, trend sparkline last 8 weeks, export CSV/XLSX); van detail page gets a "Performance" tab with the same per-day.

Same table rolled up **per vendor** (SIS vs CMS) and **per crew member** (driver on-time %, halts while that driver operated, deviations) — the bank asked "van wise", vendor and driver roll-ups cost nothing extra.

**Van hours report (asked for explicitly):** per van per day — reported (first duty start), released (last duty end), hours worked, of which moving / idle / halted / offline, included hours, OT hours, duties and km in those hours; weekly and monthly totals per van and per vendor; days under 4 h flagged (van paid but barely used) and days over the shift flagged (OT). Timeline view in §1.2 shows the same hours as bars.

**Cost analytics (from the same roll-up):** van-days by band (< 50 km / 50–80 / 80–120 / > 120 km) — tells the bank whether 80 km is the right slab; OT hours trend per vendor and per crew member, with the hour-of-day view showing *when* OT starts; vendor comparison on cost per km and cost per stop; "what-if": re-price last month with a different included-km or OT rate before renegotiating.

## 1.2 Hourly analytics

- **Hour-of-day heatmap** (24 columns × days or × vans): vans moving, stops served, unplanned halts, deviations per hour. Shows the bank when the fleet actually runs, when halts cluster (lunch, end of day), and when branches are served late.
- **Duty timeline per van** (Gantt-style): one bar per duty with coloured segments moving / idle / halted-at-stop / halted-unplanned / offline, stops as ticks with arrival time, deviations as red marks. This is the picture the bank asked for when they said "hour".
- **Branch service hour**: for each branch/ATM, average arrival hour and spread; list of branches served after `branch_cutoff` (tenant, e.g. 14:00).
- **Peak hour table**: busiest hours by stops served and by km.

Filters everywhere: date range, vendor, van, chest, region, branch. Export CSV/XLSX.

## 1.3 Route deviation analytics

Already computed per fix (round 7). Add the roll-ups:

- **Deviation summary** per van / vendor / route (chest → first stop pattern) for the period: number of deviations, total minutes off corridor, max distance, km driven off corridor, % of duties with ≥ 1 deviation.
- **Top deviating vans / drivers** list with drill-down to the duty record map (already built).
- **Repeat deviation spots**: cluster deviation start points within 300 m; if the same spot shows up on ≥ 3 duties, list it as "habitual deviation at <nearest location>, n times" — usually a shortcut, a fuel pump or a home. This is the one the bank will act on.
- **Unplanned halt hot-spots** the same way (≥ 3 halts within 300 m).
- Deviation + halt **cost line**: extra km × vendor per-km rate = money leaking; shown on the vendor roll-up and on the bill (§2.4) as a deduction candidate.

## 1.4 Dashboard additions

Tiles: on-time % today · vans under-performing this week · deviations today · unplanned halt minutes today · pending bills. Each tile links to the report with the filter pre-set.

## 1.5 Data / jobs

- Nightly job `perf_rollup` writes `van_perf_daily` (van_id, date, all metrics, score, flags), `vendor_perf_daily`, `crew_perf_daily`, `hourly_rollup` (van_id, date, hour, moving_min, idle_min, halted_min, offline_min, stops, halts, deviations), `deviation_clusters`, `halt_clusters`. Weekly/monthly = sum of daily. Re-run for a day when a duty is edited (odometer keyed later).
- All reports read from the roll-ups, never from raw telemetry, so they open instantly.
- Tenant settings: `ontime_grace_min`, `perf_weights`, `perf_threshold`, `branch_cutoff`, `cluster_radius_m` (300).

## 1.6 Every analytic is a report — all downloadable

Rule for the whole module: **anything that is shown as a table, chart, heatmap or timeline can be downloaded for a date range.** Each analytics screen has the same bar at the top: date range (presets today / this week / this month / last month / FY / custom), vendor, van, chest, region → **Download CSV · XLSX · PDF** (PDF = the screen as printed with the filters in the header; XLSX = the data with one sheet per breakdown). The Reports page lists every report in one catalogue with a "last downloaded" column, and reports can be **scheduled** (daily / weekly / monthly to named emails, as XLSX/PDF) — e.g. van performance every Monday to the regional supervisor, bills issued last month to accounts on the 1st. All downloads logged (user, time, report, filters) for audit.

Report catalogue: Van performance · Vendor performance · Crew performance · Van hours worked · Hourly heatmap · Duty timeline · Deviation summary · Deviation & halt hot-spots · Branch service hours · Unplanned halts · KM reconciliation (GPS / odometer / gate) · Compliance (documents expiring / missing) · Duties · Work orders · Alerts log · Expenses (toll / parking) · Bills · Bill lines · Audit trail (approvals) · Movement passes issued · Device uptime.

# 2. Billing — generated from the portal only

Rule from the bank: **no vendor invoice is accepted unless it is produced by Track0tic.** The portal is the single source of billable km, trips and pass-through expenses; the vendor's own invoice, if any, must quote the Track0tic bill number and match it.

## 2.1 Rate card — contract components, dynamic per bank and per vendor

**All figures in this section are examples only — nothing is fixed in code.** A typical CIT contract looks like: *₹1,200 or ₹1,500 per van per day including 60 or 80 km; beyond that ₹18–20 per km; overtime for driver/crew beyond the shift* — every number differs by bank, by vendor and by contract year, and is entered by the bank in the rate card. Another bank or vendor will have different numbers or different components, so the rate card is **a list of components, each switchable, with its own figure**, not a fixed formula:

| Component | Fields | Billing line it produces |
|---|---|---|
| **Daily rate** | ₹ per van per day (e.g. 1,200 / 1,500 — any value) · **included km per day** (e.g. 60 / 80 — any value) · counts on: every day van is on duty / every calendar day / working days · minimum billable days per month (optional) | one line per van-day |
| **Excess km** | slabs (example: 0–80 km included · 81–150 km ₹20 · > 150 km ₹18; any boundaries, any rates (any number of slabs; one slab = flat rate) · computed **per day per van** (all duties of the day summed) or per duty (tenant choice) | one line per van-day with km above the slab |
| **Hourly / van hours** | ₹ per van-hour (for hour-based contracts) · or included hours per day inside the daily rate (e.g. 10) · **van OT ₹ per hour** beyond included hours · rounding · cap | one line per van-day: hours worked, hours beyond included, amount |
| **Overtime (OT) — crew** | standard shift hours per day (e.g. 10) · OT ₹ per hour **per role** (driver ₹X, custodian ₹Y, gunman ₹Z) · rounding (15 min) · cap per day · night premium multiplier (22:00–06:00) · holiday multiplier | one line per crew member per day; hours = sum of that person's duty time (duty start → end on the phone, as confirmed on board) minus standard shift |
| **Per trip** | ₹ per duty / per stop (for vendors billed that way) | per duty / per stop |
| **Waiting** | free wait minutes at chest/branch · ₹ per hour beyond | per duty |
| **Toll / parking pass-through** | on/off · cap per item · receipt mandatory | per verified expense |
| **Extra crew on request** | ₹ per extra gunman/custodian-day when the bank asks for above-standard crew | per crew-day |
| **Deductions** | halt beyond allowance ₹/min · deviation extra km × rate · crew shortfall ₹/duty · late start | per duty, as candidates the bank accepts/waives |
| **Taxes** | GST % per component (service vs reimbursement) | summary |

Rules: the bank user enters all values on the Rate card screen; the system only applies the formula. Versioned per vendor, valid-from/to, approved by the three-person rule; old bills keep their version. A bank/tenant can have different cards for different vendors (SIS per-day + excess km + OT; CMS per-trip). All figures and switches live in the card — no number is hard-coded.

**Worked example (illustrative figures only):** 2 duties, 96 km (gate), driver on duty 11.5 h, gunman 11.5 h, custodian 11.5 h, standard shift 10 h, toll ₹120 verified.
Van hours worked 11.5 h (06:30 → 18:00) → if the card has 10 included hours and van OT ₹150/h: 1.5 × 150 = ₹225 · Daily rate ₹1,500 (would be ₹1,200 on a ₹1,200 card) · excess km (96 − 80) × ₹20 = ₹320 · OT 1.5 h × (driver ₹100 + 2 × gunman ₹80 + custodian ₹80) = ₹510 · toll ₹120 → ₹2,450 + GST on the service lines. Every number on the bill PDF shows its source: gate km keyed by whom, duty times from the phone, receipt thumbnail.

**OT needs one new fact we already capture:** each crew member's time on duty comes from the crew-confirmation at duty start and the duty end on the phone (crew who were unticked mid-day are handled by "Report a problem → crew change", which closes their time). Standard shift and OT rates sit in the rate card; a **holiday calendar** per tenant drives the holiday multiplier.

## 2.2a Odometer starts at the garage / office, not at the chest

The van's day begins at the **vendor's garage or office** (its *base*), not at the bank's chest. So:

- Each van gets a **base location** (Locations → type *Vendor garage / office*, lat/long + geofence, one per van, can be shared by a vendor's fleet).
- **Opening odometer is entered at the base** when the crew starts the duty on the phone (D3); **closing odometer at the base** when the duty ends. The chest gate readings (hand-written on the movement pass, keyed by ops) stay as they are — they are the bank's own record at the chest gate.
- The duty therefore has **four readings**: base-out, chest-gate-out, chest-gate-in, base-in — and the km splits into three segments, all computed from the readings and confirmed by GPS/geofence times:
  - **positioning km** base → chest (before the gate)
  - **run km** chest → stops → chest (between the gate readings) — the part the bank's cash moved
  - **return km** chest → base
- Rate card gets one more component: **Base ↔ chest km** — *included in the daily rate* / *billable up to a cap of N km each way* / *billable in full* / *not billable* — the bank decides per vendor. Default for Axis: included in the daily rate, with run km counted against the 80 km allowance only if the bank says so (question 8).
- Analytics: positioning and return km shown separately (so a van parked far from the chest is visible), base-out → chest-gate time = reporting delay, chest-gate-in → base-in = release delay; both go into van hours worked.
- Crew phone D3: the odometer prompt reads "Opening odometer at garage / office"; if the phone is already inside the chest geofence when the duty starts, the app asks "Starting at the chest? Positioning km will be 0" so the split is never wrong. Movement pass prints base-out reading too.

**And our device km (GPS)?** The tracker runs all day regardless of odometer entries, so it gives the same three segments **independently of any human entry**: the geofence crossings at the base and at the chest gate give the times, and GPS km between those times gives positioning / run / return km. This is what the four odometer readings are checked against — each segment separately, not just the day total — so a crew that writes 45300 at the garage but actually left from home shows up as "GPS positioning 23 km vs odometer 8 km". The device also records **off-duty km** (movement outside any duty: base-in → next base-out) — reported per van so the bank can see a van being used privately on its contract. Billing never uses GPS km directly unless the card says so (`billing_km_source = gps` for vendors without a gate record); it is the verification figure, and the only one that cannot be typed.

## 2.2 Billable km — which figure

Per duty the portal has GPS km, odometer km (crew), gate km (hand-written, keyed by ops). Billing uses **one rule, set per tenant** (`billing_km_source`):

1. default **gate km** when keyed (the bank's own gate record), else odometer, else GPS;
2. if the chosen figure differs from GPS by more than `km_tolerance`, the duty is **held** ("km dispute") and cannot be billed until ops resolves it (pick a figure + reason, logged).

Duties billable only when: completed, odometer closed, no open km dispute, crew/van/vendor approved at the time of the duty, no expired vendor agreement.

## 2.3 Toll and parking — captured as actuals

**Who scans: the bank supervisor (chest / regional supervisor login), not the crew.** The crew keeps the paper toll and parking receipts and hands them over at the chest when the van returns (or at the gate). The supervisor opens **Expenses → Scan receipts** on the portal or on a phone/tablet with the supervisor login:

1. picks the van → today's duty is pre-selected (or the duty from the list) — the screen then carries a **fixed header: van number, CIT vendor, duty id, date, crew** that stays visible while the camera is open, so the supervisor confirms the receipt is for the right van before shooting;
2. for each receipt: type (Toll / Parking / Other), amount as printed, **photo** (camera, auto-cropped, 35–45 KB); the saved image is **stamped** with van · vendor · duty · scanned-by · time;
3. the system shows, next to each one, where the van was at the receipt time from the GPS track (nearest toll plaza / halt) and the cap check; the supervisor marks **Verified / Rejected (reason)** on the spot or leaves it pending for ops;
4. "Receipts handed over: n · scanned: n" is recorded on the duty; a duty closed with receipts outstanding is flagged.

Supervisor-scanned expenses carry `entry_mode = supervisor_scan` and `captured_by` = the supervisor. **Optional, off by default (tenant setting `crew_expense_capture`):** the crew can photograph a receipt on the crew phone at the toll/parking point as a pre-capture; it still needs the supervisor's scan-and-verify to reach a bill. Paper receipts are kept by the bank for the audit period as today.

**Validation at capture:** amount ≤ `expense_cap_per_item` (tenant, e.g. ₹500 toll, ₹300 parking), toll only when the duty track passes within 1 km of a known toll plaza (optional list in Locations, type = toll plaza; if the list is empty, skip the check and flag "no plaza check"), parking only when a halt ≥ `parking_min` (10 min) exists within 300 m of the capture point. Failing a check doesn't block — it marks the expense **"needs verification"**.

**Verification (portal → Billing → Expenses):** list per duty: thumbnail of receipt, amount, type, where (nearest location + distance), when, captured by, checks passed/failed. Supervisor or ops marks **Verified / Rejected (reason) / Adjusted (new amount + reason)**. Every change logged with user, time, IP. Receipts stored under the duty (S3, path by tenant/duty/expense) and included in the duty PDF and the audit pack.

## 2.4 Bill run

- **Billing → Bill runs → New**: vendor, period (month or custom), it pulls all billable duties and verified expenses not yet billed. Preview shows: duties count, km by source, trips, waiting hours, toll total, parking total, deductions, GST, grand total; per-duty lines expandable; duties on hold listed separately with the reason.
- **Deductions** (switchable per tenant): unplanned halt minutes beyond allowance, deviation extra km, duties started with crew shortfall — each as a line "deduction candidate" the bank can accept or waive, logged.
- Statuses: **Draft → Verified (ops) → Approved (bank admin) → Issued**; three different people, same rule as masters; **Disputed** (vendor query logged by ops with the vendor's reference) → **Revised** (new version, old kept) → **Paid** (manual mark with UTR/date). No edit after Issued — only Revise.
- **Bill number — auto-generated, never typed.** The bank sets the pattern **once** in Settings → Billing (e.g. `{TENANT}-{VENDOR}-{YYYY}-{MM}-{SEQ4}` → `AXIS-SIS-2026-11-0007`; sequence per tenant per financial year, resets on 1 April, no gaps, no reuse; revised bills get `-R1`, `-R2`). The number is assigned when the bill is Issued, so drafts never consume a number.
- **Download from the portal:** Billing → Bills: filter by vendor, status, **date range** (bill date or period), search by bill no.; download one bill (PDF / XLSX), or **all bills in the range as a ZIP + one consolidated XLSX** (one row per bill, one sheet per vendor) for the bank's accounts team. Every download is logged (who, when, which bills) for audit.
- Output: **Bill PDF** (bank letterhead, bill no. auto-generated as above, period, summary, duty-wise annexure with WO no., date, van, route, km by source, trips, expenses with receipt thumbnails, deductions, GST, totals, approval trail with names/time/IP) + CSV/XLSX for the bank's ERP; vendor gets the PDF by email/task link (no login).
- **Billing dashboard**: bills by status, unbilled completed duties, expenses pending verification, km disputes open.

## 2.5 Data

`rate_cards` (vendor_id, version, fields above, approved_by…) · `expenses` (duty_id, type, amount, receipt_url, lat, lng, captured_at, captured_by, entry_mode phone/portal, checks json, status, verified_by, verified_at, adjusted_amount, reason) · `km_disputes` (duty_id, gps_km, odo_km, gate_km, chosen_km, reason, resolved_by) · `rate_card_components` (card_id, type, params json, gst_pct) · `holidays` (tenant, date, name) · `crew_time` (duty_id, crew_id, on_board_from, on_board_to) · `bills` (vendor_id, bill_no, period_from/to, status, version, totals, pdf_url, approval trail) · `bill_lines` (bill_id, duty_id, type duty/km/trip/wait/toll/parking/deduction, qty, rate, amount, expense_id nullable) · tenant settings `billing_km_source`, `expense_cap_per_item`, `parking_min`, `free_wait_min`, `deductions_enabled`.

# 3. Supervisor logins

Two kinds of "supervisor" were discussed; both are bank-side users (the no-vendor-login decision stands — vendors keep getting task links).

| Role | Scope | Can | Cannot |
|---|---|---|---|
| **Chest supervisor** | one or more chests (vans, duties and WOs whose home chest is theirs) | view live tracking, duties, alerts for their chests; create WOs; key gate odometer; verify expenses; acknowledge alerts; print movement passes; see van performance for their chests | approve masters or bills; see other chests; change settings |
| **Regional supervisor** | a region (set of chests) | everything above for the region + all analytics for the region + act as **checker** in the three-person rule for their region's vendors/vans/crew | approve (stage 3); settings |

Existing roles stay: Bank admin / approver, Operator / Dispatcher (tenant-wide), Viewer, Auditor, Branch manager. Scope is enforced server-side on every query (`scope_chest_ids`), not just hidden in the UI — the auditor will check that.

**Users page — P10 redesign (feedback 28 Nov: "User Manager and adding user is not intuitive").** One screen, no wizard pop-ups: (1) user list with avatar, role chip, scope, login method, last login, status (Active / Invited / Suspended), quick filters (Supervisors, Admins, Invited, Suspended) and search; (2) **Add user panel on the same page in 3 steps** — *Who* (name, work email restricted to the bank domain, mobile optional, employee ID) → *Role & scope* (seven **role cards**, each with a one-line "what it allows" and its scope type; picking one shows the scope chooser — region / chests / branch — and a plain-English sentence "Meera will see … for these 3 chests only") → *Invite* (email link valid 48 h to set a password, or email OTP; user shows as Invited until a second admin approves); (3) "Who can do what" table under the list — one line per role: sees / can do / approvals stage / cannot. No free-form permission ticks anywhere; permissions come only from the role. Edit user = same panel pre-filled; Reset login and Resend invite as row actions; every change in the user change log.

Users page: Add user → role Supervisor → pick chests/region; the user list shows scope; supervisors log in like everyone else (password or email OTP). Alerts for a chest go to its supervisors (in-app + email, SMS optional).

# 4. Screens to add (wireframes to follow once you confirm)

P17 Reports · Van performance · P18 Hourly heatmap + duty timeline · P19 Deviation & halt hot-spots · P20 Billing · Expenses verification · P21 Billing · Bill run (preview, approve, PDF) · P22 Rate card · S1 Supervisor · Scan receipts (camera, fixed van/vendor header) · P10 Users · supervisor scope. Dashboard tiles.

# 5. Build order

1. Roll-up job + `van_perf_daily` / `hourly_rollup` (everything else reads from these)
2. Van performance report + under-performer flags + dashboard tile
3. Supervisor · Scan receipts (portal + phone, camera, fixed van/vendor header) · optional crew pre-capture
4. Expense verification screen
5. Rate card + billable-km rule + km disputes
6. Bill run → PDF/CSV, statuses, three-person approval
7. Hourly heatmap + duty timeline
8. Deviation / halt roll-ups + hot-spot clustering
9. Supervisor roles + server-side scope
10. Vendor / crew roll-ups, deductions, weekly email

# 6. Tests (section M of the handbook)

| # | Steps | Expected |
|---|---|---|
| M1 | Run roll-up for last week with the existing UAT duties | `van_perf_daily` rows for DL14CD 8888 and DL02-AX-2002; score shown; DL02 (duty auto-closed 100 h, no odometer) flagged under-performer |
| M2 | Set `perf_threshold` 90 | More vans red; "Why?" drawer lists the failing metrics |
| M3 | Hourly heatmap for 14 Nov | Halt cell at 15:00–16:00 for DL14CD 8888 (36-min halt) |
| M4 | Duty timeline TR-20261114064818 | Segments: moving, halted-unplanned 36 min and 674 min, stops ticks |
| M5 | Deviation summary after a simulated off-route duty | 1 deviation, max distance, minutes; appears in top list; hot-spot after 3 repeats |
| M6 | Supervisor: Scan receipts → van DL14CD 8888 → today's duty → Toll ₹120 photo | Header shows van · SIS · duty while camera open; saved with stamp; row shows "0.4 km from Badarpur toll plaza" from the track; thumbnail opens |
| M6a | Scan a receipt for the wrong van (header shows DL02) | Supervisor sees DL02 in the header before shooting; after save, Move to another duty allowed only with reason, logged |
| M7 | Toll ₹900 (above cap) | Saved, marked "needs verification · above cap" |
| M8 | Portal: verify / adjust ₹120 → ₹110 with reason | Status Adjusted, trail row |
| M9 | Duty with gate 18 km vs GPS 5.4 km | Held as km dispute; not in bill run until resolved |
| M10 | Rate card SIS (example values): daily ₹1,500 incl. 80 km, excess ₹20/km, OT after 10 h (driver ₹100, gunman ₹80, custodian ₹80), toll pass-through on | New version; old bills unchanged |
| M10a | Van-day with 2 duties, 96 gate km, van 06:30 → 18:00, crew 11.5 h, toll ₹120 verified | Bill lines: ₹1,500 + ₹320 + ₹510 + ₹120 (+ van OT 1.5 h × ₹150 if that component is on); GST only on service lines |
| M10f | Duty started at the garage 8 km from the chest: base-out 45300, gate-out 45308, gate-in 45380, base-in 45388 | Positioning 8 · run 72 · return 8; bill per card setting (included / capped / billable); analytics shows the split |
| M10e | Van hours report for the week | Hours worked per day per van; 11.5 h day shows 1.5 h van OT; a 3 h day flagged "under-used" |
| M10b | Van-day with 30 km | ₹1,500 only; analytics shows the day in the < 50 km band |
| M10d | Change the card to ₹1,200 incl. 60 km (new version) and re-run next month | New bills use ₹1,200/60; earlier bills unchanged |
| M10c | Crew member unticked at 14:00 via crew change | OT for that person computed to 14:00 only |
| M11 | Bill run SIS for 1–30 Nov | Preview lists billable duties, held duties separately, expenses verified only; totals + GST |
| M12 | Draft → Verified → Approved by three different users; same user twice | Allowed; refused with message |
| M13 | Issued bill → try edit | Refused; Revise creates v2, v1 kept |
| M14 | Bill PDF | Bill no. auto-generated from the pattern, annexure per duty, receipt thumbnails, approval trail |
| M14a | Issue two bills, revise the first | Numbers …-0001, …-0002, revision …-0001-R1; draft bills show "no number yet"; no gaps |
| M14b | Billing → Bills, date range 1–30 Nov, download all | ZIP of PDFs + consolidated XLSX; download logged with user and time |
| M18 | Any analytics screen → set date range → Download XLSX / PDF | File matches the screen with filters in the header; entry in the download log |
| M19 | Schedule "Van performance" weekly to a supervisor email | Arrives Monday 08:00 as XLSX + PDF |
| M15 | Supervisor (chest Rohini) logs in | Sees only Rohini vans/duties/WOs; API with another chest's id → 403 |
| M16 | Regional supervisor as checker | Can Check items of own region; cannot Approve; cannot Check other region |
| M17 | Weekly under-performer email | Sent Monday 08:00 to supervisors with CSV |

# 7. Questions for the bank (please confirm before build)

1. Toll/parking: reimbursed at actuals with receipt only, or also an allowance when the receipt is missing?
2. Deductions for halts/deviations — in scope now or just shown as "candidates"?
3. Bill approval — same three-person rule as masters, or two (ops + admin)?
4. Supervisor: chest-wise or region-wise, or both? Does the vendor's own supervisor need anything beyond the bill PDF by email/task link?
5. Is gate km the billing figure (our default), or odometer?
6. Excess km: per van per **day** (all duties summed) or per duty? Standard shift hours (10? 12?) — one figure for the van and the crew, or separate? OT rates per role or one rate? Is van time charged at all, or only crew OT?
8. Base ↔ chest km (garage/office to chest and back): included in the daily rate, capped, or billable? Does run km only (chest → stops → chest) count against the 80 km, or the whole day from the garage?
7. Daily fixed: paid for every calendar day of the contract, or only days the van reported for duty?
