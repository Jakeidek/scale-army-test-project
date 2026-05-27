# Skill: `sdr_data_map.md` — Sales deal data map

**Purpose:** Define the fields that matter for deal progression, source performance, and pipeline health.  
**Audience:** You + Claude.  
**Last updated:** [Date]

---

## Use only these fields

### `All Sales Status` 
- **Meaning:** Final outcome of a deal that reached All Sales record
- **Why it matters:** **PRIMARY METRIC** — This is where you track won vs lost deals
- **Relevant values:** Active, Won, Lost, Closed, Paused, etc. (exact values depend on your system)

### `HS Deal Stage`
- **Meaning:** Current pipeline stage from HubSpot
- **Why it matters:** Shows where deals are in the process (early, mid, advanced)
- **Relevant values:** Active, Interview Block, Candidates Sent to Clients, Letter of Intent, MSA Signed, etc.

### `HS Attribution`
- **Meaning:** Lead source or channel
- **Why it matters:** Use it to compare which sources produce deals that actually close
- **Common values:** Direct Sales, Referral, Meta Ads, Direct Traffic, Twitter Ads, LinkedIn Ads, Cold Calling, Conference, etc.

### `All Sales Account Manager`
- **Meaning:** Sales owner on the account
- **Why it matters:** Filter the dashboard to your personal or team pipeline

### `All Sales Start Date`
- **Meaning:** When the deal entered All Sales (was created)
- **Why it matters:** Use for deal timing, trending, and velocity analysis

### `All Sales End Date`
- **Meaning:** When the deal closed, won, or was terminated
- **Why it matters:** Use for conversion timing, time-to-close, and loss trend analysis

---

## What this file does NOT track

- Candidates or placements
- Show-up rate or rescheduling (requires separate calendar data)
- Recruitment-related metrics

**Focus:** Deals that became All Sales records. Leads that never reached All Sales are not included in deal analysis.

---

## How to use this file

Every time you load a new export, paste this prompt first:

```
Read sdr_data_map.md first, then load this export.
Focus on All Sales Status as the primary metric.
Only use the fields listed above.
If the export schema changes, flag it before proceeding.
```
