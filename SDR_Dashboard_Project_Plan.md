# SDR Dashboard Project Plan

**Scale Army · Sales Development Representative · v5**

Built from Marketing_2 (3,953 records). Focused on **HS Job** and **HS Deal Stage** — the two columns that define your SDR funnel: what role you're booking meetings for, and where each deal sits.

- Records: 3,953
- Primary filter: HS Job = New Meeting Booked (1,505)
- Columns: HS Job · HS Deal Stage · HS Attribution · Termination Stage

## 01. Understanding HS Job — your primary lens

HS Job tells you what role a deal is trying to fill. As an SDR, the job type "New Meeting Booked" is the one you own almost entirely — it's the stage where you're generating the top-of-funnel activity.

**Key finding**  
"New Meeting Booked" (NMB) is the SDR job type. 1,505 of 3,953 records carry this job name. Of the 368 Meeting Scheduled deals in the data, **300 (82%) are NMB jobs**. All 9 No-show records are NMB. This is your funnel.

**Important — NMB job almost never reaches All Sales Status**  
Only 2 NMB records have an All Sales Status (both Buyout). The NMB job is top-of-funnel by design — it generates the meeting, then the deal gets reclassified to a specific role (Cold Caller, SDR, Social Media Manager, etc.) once the AM takes over. **Don't expect All Sales data on NMB records — it won't be there.**

| HS Job value | Total records | SDR's job? | Where they appear |
|--------------|---------------|------------|-------------------|
| **New Meeting Booked** | 1,505 | Yes — primary | Meeting Scheduled, No-show, Re-engage, Closed Lost TOF |
| Cold Caller | 122 | Downstream | Mostly in Closed Lost — AM-owned after meeting |
| New Deal | 104 | Downstream | 27.9% TOF rate — SDR partially responsible |
| Social Media Manager | 84 | No | Recruiter/AM owned |
| SDR | 76 | Downstream | Roles being filled — not your SDR activity |
| BDR, Graphic Designer, Video Editor… | varies | No | Placement roles — AM/Recruiter territory |

## 02. Your SDR numbers — from HS Deal Stage

Filtered to the stages you're responsible for. All figures from the full dataset unless noted as NMB-only.

- Meetings booked: **368** (Meeting Scheduled (300 NMB))
- No-shows: **9** (all NMB job)
- Show-up rate: **97.6%** (368 ÷ (368 + 9))
- Closed Lost TOF: **548** (239 are NMB job)
- Closed Lost (all): **1,155** (TOF + MOF + generic)
- Re-engage queue: **1,732** (936 are NMB job)

### How HS Deal Stage maps to your SDR responsibilities

**You own — active work**  
- Meeting Scheduled
- Links Sent: JD/…
- To Reach Out
- No-show

**You monitor — warm pipeline**  
- Re-engage
- Check-in Needed
- Search Paused

**You report on — lost**  
- Closed Lost TOF
- Closed Lost MOF
- Closed Lost

### NMB funnel table

| HS Deal Stage | All jobs | NMB job only | NMB share | SDR responsibility |
|---------------|----------|--------------|-----------|---------------------|
| Meeting Scheduled | 368 | 300 | 81.5% | You book this |
| No-show | 9 | 9 | 100% | You track this |
| Links Sent: JD/Stripe/… | 102 | 8 | 7.8% | You send these |
| Re-engage | 1,732 | 936 | 54% | You work these back |
| Closed Lost TOF | 548 | 239 | 43.6% | Your loss rate |
| Closed Lost MOF | 328 | 5 | 1.5% | AM territory |
| Closed Lost (generic) | 279 | 0 | 0% | AM territory |

**Key insight — Closed Lost MOF is not your problem**  
Only 5 NMB records end in Closed Lost MOF. Once a deal moves past the meeting and gets assigned a real role name, it's AM-owned. **Your Closed Lost number to watch is TOF only: 239 NMB records.** The other 309 TOF losses belong to other job types and are outside your direct control.

## 03. Meeting rate by source — NMB job only

Which attribution channels are sending you NMB leads that actually book, and which are padding the re-engage queue. Filtered to New Meeting Booked job records only.

| Source | NMB leads | Meetings booked | Meeting rate | TOF lost | TOF rate |
|--------|-----------|-----------------|--------------|----------|----------|
| Imported For Cold Calling | 320 | 155 | **48.4%** | 66 | 20.6% |
| Meta Ads - Deal IG | 35 | 12 | 34.3% | 14 | **40.0%** |
| Meta Ads | 592 | 89 | 15.0% | 102 | 17.2% |
| Referral | 39 | 5 | 12.8% | 7 | 17.9% |
| Direct Traffic | 159 | 8 | 5.0% | 8 | 5.0% |
| Twitter Ads | 199 | 4 | 2.0% | 4 | 2.0% |
| Reddit Ads | 38 | 0 | 0% | 0 | 0% |

**Cold calling is 3× better than Meta Ads for NMB**  
Cold calling converts NMB leads to meetings at **48.4%** — three times Meta Ads (15%). Meta Ads sends the most volume (592 NMB leads) but the majority sit in re-engage. If you're choosing where to spend outreach time, cold calling delivers the highest return on NMB deals by a wide margin.

## 04. Dashboard proposals

Three dashboards — all filtered primarily to HS Job = New Meeting Booked, with HS Deal Stage as the core metric on each.

### Dashboard 1: New meetings booked & no-shows (Build first · Daily view)
Your core SDR scorecard. Tracks Meeting Scheduled count, No-show count, show-up rate, and Links Sent — all filtered to NMB job. Week-over-week trend line. Personal view by HS Deal Owner.

**Columns used:** HS Job, HS Deal Stage, HS Deal Owner, HS Attribution

### Dashboard 2: Closed Lost TOF tracker (Build second · Weekly view)
239 NMB records lost at TOF — broken down by attribution source and trended week-over-week. Shows your TOF loss rate for NMB specifically, so you're not being measured against AM-owned losses.

**Columns used:** HS Job, HS Deal Stage, Termination Stage, HS Attribution

### Dashboard 3: Re-engage queue prioritisation (Build third · Weekly view)
936 NMB re-engage leads — ranked by source quality. Cold calling re-engages float to the top (48.4% meeting rate when fresh). Direct Traffic and Twitter Ads sit at the bottom. Use this as your weekly call-back list.

**Columns used:** HS Job, HS Deal Stage, HS Attribution, HS Candidate Start Date

### Dashboard 4: Source quality scorecard (Build fourth · Source quality)
NMB meeting rate vs TOF loss rate side-by-side per attribution channel. One view that tells you and your manager which channels are worth pursuing and which are generating dead weight at the top of your funnel.

**Columns used:** HS Job, HS Attribution, HS Deal Stage, Termination Stage

## 05. Build order

Six steps in sequence. Skills before dashboards — always.

1. **Confirm data source & tool** (Prerequisite)  
   Live HubSpot API or CSV export? Dashboard tool? Locked before anything else — every downstream decision depends on it.

2. **Write the three markdown skills** (Skills)  
   Write `sdr_data_map.md`, `sdr_weekly_report.md`, and `sdr_new_data.md`. The data map must establish that the primary filter is always **HS Job = "New Meeting Booked"** before analysing any deal stage. Without this, your numbers include AM-owned deals and your TOF rate looks far worse than it actually is.

3. **Build Dashboard 1 — New meetings booked & no-shows** (Core)  
   Meeting Scheduled, No-show, show-up rate, Links Sent — all NMB job, filtered to your HS Deal Owner. This is the dashboard you check daily and report from weekly. Get manager sign-off before building anything else.

4. **Build Dashboard 2 — Closed Lost TOF tracker** (Core)  
   239 NMB TOF losses by source, week-over-week. Isolating NMB here is critical — the full dataset has 548 TOF losses but 309 of those are other job types. Your actual SDR TOF number is 239.

5. **Build Dashboards 3 & 4 — Re-engage queue + source quality** (Expand)  
   936 NMB re-engage leads prioritised by source quality, and the source quality scorecard (meeting rate vs TOF rate per channel). Build once Dashboards 1 and 2 are stable.

6. **Operationalize — weekly refresh rhythm** (Ongoing)  
   Export → validate via `sdr_new_data.md` → generate report via `sdr_weekly_report.md` → refresh all four dashboards. Target under 10 minutes weekly.

## 06. Markdown skills to write

Three `.md` files. Written once before any dashboard is built. Pasted into Claude whenever you're working with new data — they carry all the column rules so you never re-explain the NMB filter or the stage groupings.

### sdr_data_map.md — Column rules & SDR filter definitions

**What to write in it**
- **Primary filter rule:** always apply HS Job = "New Meeting Booked" first. All SDR metrics are NMB-scoped unless explicitly stated otherwise.
- **Stage groupings:** Active (Meeting Scheduled, Links Sent, To Reach Out, No-show) / Monitor (Re-engage, Check-in Needed) / Lost (Closed Lost TOF, Closed Lost MOF, Closed Lost)
- **TOF scope:** use Termination Stage = TOF for TOF losses — not HS Deal Stage name
- Show-up rate formula: Meeting Scheduled ÷ (Meeting Scheduled + No-show)
- NMB TOF loss rate: Closed Lost TOF NMB ÷ total NMB records
- Known quirk: "Re-engage" and "Re-Engage" — merge these as one group
- Columns to ignore: all Ashby, Deel, All Sales (NMB has no All Sales data)

**How to use it**  
Start every Claude session with this:  
"Read sdr_data_map.md. Load this export. Apply HS Job = "New Meeting Booked" as the primary filter for all SDR metrics. Flag any new HS Job values or HS Deal Stage values not in the map."

*Without the NMB filter, your meeting count looks like 368 (all jobs) instead of 300, and your TOF rate includes 309 losses from AM-owned deals. The NMB filter is the single most important rule in this skill.*

### sdr_weekly_report.md — Weekly standup format

**What to write in it**
- Row format: metric / this week / last week / delta
- Row 1: New meetings booked (NMB, Meeting Scheduled)
- Row 2: No-shows (NMB only)
- Row 3: Show-up rate %
- Row 4: Closed Lost TOF — NMB only (not the full 548)
- Row 5: Re-engage queue — NMB count (936)
- Row 6: Top source this week by meeting rate
- Note on Closed Lost: clearly label NMB vs total so manager sees the right number

**How to use it**  
Every Monday:  
"Using sdr_weekly_report.md as the format and sdr_data_map.md for column rules, generate my weekly SDR report from this export. Previous week: [paste]. Output a table I can paste into Slack."

*Confirm the six metrics with your manager first. Once agreed and written into the skill, the format locks — no drift week to week.*

### sdr_new_data.md — New export validation checklist

**What to write in it**
- Total row count baseline: 3,953
- NMB job count baseline: 1,505 — flag if it drops
- Meeting Scheduled NMB baseline: 300
- No-show baseline: 9 (100% NMB — alert if non-NMB no-shows appear)
- Closed Lost TOF NMB baseline: 239
- Stage duplicate check: "Re-engage" vs "Re-Engage" — merge before counting
- New HS Job values? List for review — could be new roles the team is filling
- New HS Deal Stage values? Flag before dashboard update

**How to use it**  
First step with any new CSV:  
"Follow sdr_new_data.md. New export attached. Previous: 3,953 rows, 1,505 NMB records, 300 Meeting Scheduled NMB, 9 No-shows. Run every check and give me pass/fail before anything else."

*If NMB count drops unexpectedly, the job field may have been renamed upstream. That would break every filter in your dashboards simultaneously — catch it here first.*

## 07. How new data flows through the system

1. **Export arrives** — HubSpot CSV or API pull
2. **Validate** — `sdr_new_data.md` — NMB count, stage baselines, duplicates
3. **Weekly report** — `sdr_weekly_report.md` — NMB-filtered, Slack-ready
4. **Refresh** — All four dashboards updated from clean data

### What the skills prevent

| Risk | Without the skill | Caught by |
|------|-------------------|-----------|
| Meeting count uses all jobs (368) instead of NMB only (300) | You're credited for meetings you didn't book | sdr_data_map — NMB filter rule |
| TOF loss count uses all jobs (548) instead of NMB (239) | Your loss rate looks 2× worse than reality | sdr_data_map — NMB filter + TOF rule |
| "Re-engage" vs "Re-Engage" duplicate stage | Re-engage queue undercounted | sdr_new_data checklist |
| HS Job value renamed upstream | NMB filter returns zero records — dashboards break silently | sdr_new_data — NMB count baseline |
| New HS Deal Stage added by ops | Stage miscounted or ignored | sdr_new_data checklist |

## 08. Phased task plan

### Week 1: Decisions + write the three skills (Steps 1–2)
- [ ] Confirm data source — live HubSpot or CSV export? Who exports, when, and where does the file land? (SDR + RevOps)
- [ ] Confirm dashboard tool with manager (SDR + Manager)
- [ ] Agree the 6 weekly report metrics with manager before writing the skill (Suggested: meetings booked (NMB), no-shows, show-up rate, TOF losses (NMB), re-engage queue (NMB), top source by meeting rate.) (SDR + Manager)
- [ ] Write `sdr_data_map.md` — NMB filter rule at the top, stage groupings, formulas, known quirks
- [ ] Write `sdr_weekly_report.md` — agreed 6-metric format
- [ ] Write `sdr_new_data.md` — baselines: 3,953 rows / 1,505 NMB / 300 meetings / 9 no-shows / 239 TOF

### Week 2: Build Dashboards 1 & 2 (Steps 3–4)
- [ ] Dashboard 1 — meetings booked & no-shows: NMB filter applied, show-up rate calculated, filtered by HS Deal Owner (Verify: meeting count should be 300 (NMB), not 368 (all jobs). If it shows 368, the NMB filter isn't applied.) (SDR)
- [ ] Dashboard 2 — Closed Lost TOF: 239 NMB losses by source, week-over-week trend (Verify: TOF count should be 239 (NMB), not 548 (all jobs). Use Termination Stage = TOF as the filter, not HS Deal Stage name.) (SDR)
- [ ] Validate both against sdr_new_data.md before manager review
- [ ] Manager sign-off on Dashboards 1 & 2 (SDR + Manager)

### Week 3: Build Dashboards 3 & 4 (Step 5)
- [ ] Dashboard 3 — re-engage queue: 936 NMB leads ranked by source meeting rate (Cold calling re-engages at top (48.4% meeting rate when fresh). Twitter Ads and Reddit Ads at bottom (near 0% meeting rate for NMB).) (SDR)
- [ ] Dashboard 4 — source quality scorecard: NMB meeting rate vs TOF rate per attribution channel (One view your manager can use to evaluate lead quality by channel. Cold calling (48.4% meeting / 20.6% TOF) vs Meta Ads (15% / 17.2%).) (SDR)

### Week 4: Operationalize (Step 6)
- [ ] Run the full weekly routine end-to-end — time it, target under 10 minutes
- [ ] Set data refresh schedule — auto if live, calendar reminder if CSV (SDR + RevOps)
- [ ] Update NMB baseline in `sdr_new_data.md` each month as records grow
- [ ] Review source quality scorecard monthly — is cold calling still the top converter? Has a new attribution source appeared? (SDR + Manager)

## 09. Open decisions before you build

- **Dashboard tool** — HubSpot native, Looker Studio, or other? Determines how the HS Job filter is applied and whether NMB scoping is a simple dropdown or requires a calculated field.
- **Live vs CSV** — Live connection means NMB count and meeting stages update in real time. CSV means the validation checklist runs every time before the dashboards are refreshed.
- **No-show stage usage** — Only 9 No-show records in 3,953 rows, all NMB. Is this stage actively used by everyone on the team, or mostly ignored? If ignored, show-up rate is being underestimated. Worth a quick check with your manager before publishing that metric.
- **Deal Owner deduplication** — Deactivated user names appear in HS Deal Owner. Confirm which name maps to you before building the personal filter — a deactivated version of your name would exclude your own records from every dashboard.

---

Scale Army · SDR Dashboard Project Plan · v5  
3,953 records · NMB job: 1,505 · 4 dashboards · 3 skills · HS Job + HS Deal Stage

## Dashboard Goal

To provide SDRs with actionable insights into their performance metrics, focusing on show-up rate, closed lost (TOF), new meetings booked, re-engage queue, and source quality, all filtered to NMB (New Meeting Booked) jobs to ensure accurate attribution of SDR-owned activities.

## Specific Data Sources

- **Primary Data Source:** HubSpot Marketing_2 export (3,953 records)
- **Key Columns:**
  - HS Job: Defines the role being filled (primary filter: "New Meeting Booked" for SDR metrics)
  - HS Deal Stage: Current status of the deal (e.g., Meeting Scheduled, No-show, Re-engage, Closed Lost TOF)
  - HS Attribution: Source of the lead (e.g., Imported For Cold Calling, Meta Ads)
  - Termination Stage: For TOF losses (Termination Stage = TOF)
  - HS Deal Owner: SDR responsible
  - HS Candidate Start Date: For re-engage prioritization
- **Data Access:** CSV export or live HubSpot API
- **Scope:** Filtered to HS Job = "New Meeting Booked" (1,505 records) for SDR-relevant metrics

## Markdown Skills Guiding Future Work

The following markdown files define the rules, formats, and checklists for consistent data handling and reporting:

- `skills/sdr_data_map.md`: Column rules, NMB filter, stage groupings, formulas
- `skills/sdr_weekly_report.md`: Weekly standup format with 6 key metrics
- `skills/sdr_new_data.md`: Validation checklist for new data exports

These skills ensure that all future work maintains the NMB filter and accurate SDR attribution.

## Interactive Features Checklist

Build features one by one, checking off as completed:

- [ ] **Dashboard 1: New Meetings Booked & No-Shows** - Daily view with Meeting Scheduled count, No-show count, show-up rate, Links Sent; filtered to NMB and HS Deal Owner; week-over-week trends.
- [ ] **Dashboard 2: Closed Lost TOF Tracker** - Weekly view of 239 NMB TOF losses by source; week-over-week trends.
- [ ] **Dashboard 3: Re-Engage Queue Prioritization** - Weekly view of 936 NMB re-engage leads ranked by source meeting rate.
- [ ] **Dashboard 4: Source Quality Scorecard** - Side-by-side NMB meeting rate vs TOF rate per attribution channel.
- [ ] **Data Validation Automation** - Integrate sdr_new_data.md checks into data import process.
- [ ] **Weekly Report Generation** - Automate sdr_weekly_report.md output from dashboards.
- [ ] **Personal Filtering** - Add HS Deal Owner dropdown for individual SDR views.
- [ ] **Trend Charts** - Add week-over-week line charts to Dashboards 1 and 2.
- [ ] **Source Drill-Down** - Clickable sources in Dashboard 4 to filter other dashboards.
- [ ] **Alerts** - Notifications for anomalies (e.g., NMB count drop, new stages).
- [ ] **Export Functionality** - Download weekly reports as CSV/PDF.
- [ ] **Mobile Responsiveness** - Ensure dashboards work on mobile devices.
- [ ] **Historical Data Loading** - Load past weeks for trend analysis.
- [ ] **Manager Overrides** - Allow manager to adjust baselines in skills files.
- [ ] **Integration with Slack** - Auto-post weekly reports to Slack channel.