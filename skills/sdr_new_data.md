# Skill: `sdr_new_data.md` — New export validation checklist

**Purpose:** Validate any new export before refreshing the sales dashboards.  
**Audience:** You + Claude.  
**Last updated:** [Date]

---

## Instructions for Claude

Check this export before updating dashboards. If any expected field is missing or any status/attribution values have changed, stop and flag it.

---

## Required fields

- `All Sales Status` (**PRIMARY**)
- `HS Deal Stage`
- `HS Attribution`
- `All Sales Account Manager`
- `All Sales Start Date`
- `All Sales End Date`

If any field is missing, do not proceed.

---

## Key validation checks

- [ ] The file parses cleanly as CSV
- [ ] The row count is within expected range
- [ ] `All Sales Status` is not blank in >20% of rows
- [ ] `HS Deal Stage` values match historical expectations
- [ ] `HS Attribution` values match historical expectations
- [ ] `All Sales Account Manager` values are expected
- [ ] No unexpected schema changes

---

## Expected `All Sales Status` values

(Get these from your system — common values might include:)
- Active
- Won
- Lost
- Closed
- Paused
- (Others specific to your system)

---

## Expected `HS Deal Stage` values

- Active
- Interview Block
- Candidates Sent to Clients
- Letter of Intent Sent
- Letter of Intent Signed
- Invoice Sent
- MSA/Addend Signed
- Closed Won
- Closed Lost
- Trial Period
- (Others)

---

## Expected attribution channels

- Direct Sales
- Referral
- Meta Ads
- Direct Traffic
- LinkedIn Ads
- Twitter Ads
- Google Ads
- Conference
- Cold Calling
- Organic Search
- Organic Social
- Upsell
- (Others specific to your channels)

---

## If validation passes

```
Data validation passed.
Proceed to refresh:
1. Dashboard 1 — Pipeline stage distribution
2. Dashboard 2 — Source deal performance
3. Dashboard 3 — All Sales Status outcomes
```

## If validation fails

```
Stop.
List the issues.
Ask your team if the export schema changed.
Do not refresh dashboards until the issues are resolved.
```
