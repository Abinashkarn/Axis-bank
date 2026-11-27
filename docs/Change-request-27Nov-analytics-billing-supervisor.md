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
| Moving hours, idle hours, halted hours, **utilisation %** | device state log (round 7) | utilisation = moving ÷ duty hours |
| Unplanned halts (count, minutes) | halts | |
| Route deviations (count, max off-corridor m, minutes) | route_deviation events | only duties with route_mode ≠ none |
| Out-of-order stops | stop_out_of_order | |
| Device offline minutes during duty, low-battery events | alerts | |
| Crew shortfalls (duties started below standard crew) | duty crew_warning | |
| Document status (van papers expired / expiring) | documents | |
| Toll + parking claimed (₹, count) | expenses (§2) | |

**Performance score (0–100)** per van per period, so the bank gets one number and a ranking:

```
score = 30 × on-time%  + 20 × utilisation%  + 15 × (1 − unplanned-halt-min / duty-min)
      + 15 × (1 − deviation-min / duty-min) + 10 × (1 − km-gap%)  + 10 × doc-ok (1/0)
```
Weights are a tenant setting (`perf_weights`), shown next to the score so the bank can tune them.

**Under-performed** = score < `perf_threshold` (default 70) **or** any hard flag: on-time < 80 %, > 2 unplanned halts > 20 min in a week, any deviation > 2 km, km gap > tolerance on > 20 % of duties, duty started with expired papers. Under-performers show red in the list, on the dashboard tile "Vans under-performing this week · n", and in a weekly email/CSV to the bank supervisor.

Screens: **Reports → Van performance** (table, sortable, red/amber/green, score column, "Why?" drawer listing the metrics that pulled the score down, trend sparkline last 8 weeks, export CSV/XLSX); van detail page gets a "Performance" tab with the same per-day.

Same table rolled up **per vendor** (SIS vs CMS) and **per crew member** (driver on-time %, halts while that driver operated, deviations) — the bank asked "van wise", vendor and driver roll-ups cost nothing extra.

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

# 2. Billing — generated from the portal only

Rule from the bank: **no vendor invoice is accepted unless it is produced by Track0tic.** The portal is the single source of billable km, trips and pass-through expenses; the vendor's own invoice, if any, must quote the Track0tic bill number and match it.

## 2.1 Rate card (per vendor, versioned, approved via the three-person rule)

Fields: billing basis (per km / per trip / fixed monthly + km — already on the vendor master), rate per km, rate per trip, fixed monthly, minimum km per duty, waiting charge per hour beyond `free_wait_min`, night/holiday multiplier, **toll pass-through yes/no**, **parking pass-through yes/no**, expense cap per duty, GST %, valid from / to. Changing a rate creates a new version; old bills keep the version they were made with.

## 2.2 Billable km — which figure

Per duty the portal has GPS km, odometer km (crew), gate km (hand-written, keyed by ops). Billing uses **one rule, set per tenant** (`billing_km_source`):

1. default **gate km** when keyed (the bank's own gate record), else odometer, else GPS;
2. if the chosen figure differs from GPS by more than `km_tolerance`, the duty is **held** ("km dispute") and cannot be billed until ops resolves it (pick a figure + reason, logged).

Duties billable only when: completed, odometer closed, no open km dispute, crew/van/vendor approved at the time of the duty, no expired vendor agreement.

## 2.3 Toll and parking — captured as actuals

**On the crew phone (new, during duty):** button **Add expense** → type (Toll / Parking / Other-allowed), amount ₹, **photo of the receipt** (camera, 1 shot, auto-compressed, 35–45 KB target), location and time auto-captured from the phone/last fix, optional note. Saved against the duty immediately; works offline, uploads when back online. Receipt photo = the scan the bank wants saved.

Also allowed **from the portal** (ops / supervisor) after the duty, for receipts handed over at the chest: same fields + "entered by" and "keyed from paper receipt".

**Validation at capture:** amount ≤ `expense_cap_per_item` (tenant, e.g. ₹500 toll, ₹300 parking), toll only when the duty track passes within 1 km of a known toll plaza (optional list in Locations, type = toll plaza; if the list is empty, skip the check and flag "no plaza check"), parking only when a halt ≥ `parking_min` (10 min) exists within 300 m of the capture point. Failing a check doesn't block — it marks the expense **"needs verification"**.

**Verification (portal → Billing → Expenses):** list per duty: thumbnail of receipt, amount, type, where (nearest location + distance), when, captured by, checks passed/failed. Supervisor or ops marks **Verified / Rejected (reason) / Adjusted (new amount + reason)**. Every change logged with user, time, IP. Receipts stored under the duty (S3, path by tenant/duty/expense) and included in the duty PDF and the audit pack.

## 2.4 Bill run

- **Billing → Bill runs → New**: vendor, period (month or custom), it pulls all billable duties and verified expenses not yet billed. Preview shows: duties count, km by source, trips, waiting hours, toll total, parking total, deductions, GST, grand total; per-duty lines expandable; duties on hold listed separately with the reason.
- **Deductions** (switchable per tenant): unplanned halt minutes beyond allowance, deviation extra km, duties started with crew shortfall — each as a line "deduction candidate" the bank can accept or waive, logged.
- Statuses: **Draft → Verified (ops) → Approved (bank admin) → Issued**; three different people, same rule as masters; **Disputed** (vendor query logged by ops with the vendor's reference) → **Revised** (new version, old kept) → **Paid** (manual mark with UTR/date). No edit after Issued — only Revise.
- Output: **Bill PDF** (bank letterhead, bill no. `AXIS-SIS-2026-11-0007`, period, summary, duty-wise annexure with WO no., date, van, route, km by source, trips, expenses with receipt thumbnails, deductions, GST, totals, approval trail with names/time/IP) + CSV/XLSX for the bank's ERP; vendor gets the PDF by email/task link (no login).
- **Billing dashboard**: bills by status, unbilled completed duties, expenses pending verification, km disputes open.

## 2.5 Data

`rate_cards` (vendor_id, version, fields above, approved_by…) · `expenses` (duty_id, type, amount, receipt_url, lat, lng, captured_at, captured_by, entry_mode phone/portal, checks json, status, verified_by, verified_at, adjusted_amount, reason) · `km_disputes` (duty_id, gps_km, odo_km, gate_km, chosen_km, reason, resolved_by) · `bills` (vendor_id, bill_no, period_from/to, status, version, totals, pdf_url, approval trail) · `bill_lines` (bill_id, duty_id, type duty/km/trip/wait/toll/parking/deduction, qty, rate, amount, expense_id nullable) · tenant settings `billing_km_source`, `expense_cap_per_item`, `parking_min`, `free_wait_min`, `deductions_enabled`.

# 3. Supervisor logins

Two kinds of "supervisor" were discussed; both are bank-side users (the no-vendor-login decision stands — vendors keep getting task links).

| Role | Scope | Can | Cannot |
|---|---|---|---|
| **Chest supervisor** | one or more chests (vans, duties and WOs whose home chest is theirs) | view live tracking, duties, alerts for their chests; create WOs; key gate odometer; verify expenses; acknowledge alerts; print movement passes; see van performance for their chests | approve masters or bills; see other chests; change settings |
| **Regional supervisor** | a region (set of chests) | everything above for the region + all analytics for the region + act as **checker** in the three-person rule for their region's vendors/vans/crew | approve (stage 3); settings |

Existing roles stay: Bank admin / approver, Operator / Dispatcher (tenant-wide), Viewer, Auditor, Branch manager. Scope is enforced server-side on every query (`scope_chest_ids`), not just hidden in the UI — the auditor will check that.

Users page: Add user → role Supervisor → pick chests/region; the user list shows scope; supervisors log in like everyone else (password or email OTP). Alerts for a chest go to its supervisors (in-app + email, SMS optional).

# 4. Screens to add (wireframes to follow once you confirm)

P17 Reports · Van performance · P18 Hourly heatmap + duty timeline · P19 Deviation & halt hot-spots · P20 Billing · Expenses verification · P21 Billing · Bill run (preview, approve, PDF) · P22 Rate card · D7 Crew phone · Add expense (camera) · P10 Users · supervisor scope. Dashboard tiles.

# 5. Build order

1. Roll-up job + `van_perf_daily` / `hourly_rollup` (everything else reads from these)
2. Van performance report + under-performer flags + dashboard tile
3. Crew phone Add expense (camera, offline queue) + portal expense entry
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
| M6 | Phone: Add expense Toll ₹120 with photo during a duty | Saved offline, uploads; appears under duty with location "1.2 km from <location>"; receipt thumbnail opens |
| M7 | Toll ₹900 (above cap) | Saved, marked "needs verification · above cap" |
| M8 | Portal: verify / adjust ₹120 → ₹110 with reason | Status Adjusted, trail row |
| M9 | Duty with gate 18 km vs GPS 5.4 km | Held as km dispute; not in bill run until resolved |
| M10 | Rate card SIS per km ₹28, toll pass-through on | New version; old bills unchanged |
| M11 | Bill run SIS for 1–30 Nov | Preview lists billable duties, held duties separately, expenses verified only; totals + GST |
| M12 | Draft → Verified → Approved by three different users; same user twice | Allowed; refused with message |
| M13 | Issued bill → try edit | Refused; Revise creates v2, v1 kept |
| M14 | Bill PDF | Bill no., annexure per duty, receipt thumbnails, approval trail |
| M15 | Supervisor (chest Rohini) logs in | Sees only Rohini vans/duties/WOs; API with another chest's id → 403 |
| M16 | Regional supervisor as checker | Can Check items of own region; cannot Approve; cannot Check other region |
| M17 | Weekly under-performer email | Sent Monday 08:00 to supervisors with CSV |

# 7. Questions for the bank (please confirm before build)

1. Toll/parking: reimbursed at actuals with receipt only, or also an allowance when the receipt is missing?
2. Deductions for halts/deviations — in scope now or just shown as "candidates"?
3. Bill approval — same three-person rule as masters, or two (ops + admin)?
4. Supervisor: chest-wise or region-wise, or both? Does the vendor's own supervisor need anything beyond the bill PDF by email/task link?
5. Is gate km the billing figure (our default), or odometer?
