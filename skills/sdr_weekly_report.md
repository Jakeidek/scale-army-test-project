# Skill: `sdr_weekly_report.md` — Weekly sales report template

**Purpose:** Standardizes weekly reporting for deal outcomes, source performance, and pipeline health.  
**Audience:** You + Claude.  
**Last updated:** [Date]

---

## Instructions for Claude

Using `sdr_data_map.md` for definitions, generate this report from the latest export. Compare to last week's snapshot and calculate the delta.

**Output:** A markdown table ready for Slack or standup.

---

## Weekly Sales Report

```
# Weekly Deal Report — [Your Name]
**Week of:** [Date]
**Report generated:** [Date]

## Deal Scorecard

| Metric | This Week | Last Week | Delta |
|--------|-----------|-----------|-------|
| **Active deals** | [COUNT] | [COUNT] | [+/-] |
| **Deals won** | [COUNT] | [COUNT] | [+/-] |
| **Deals lost** | [COUNT] | [COUNT] | [+/-] |
| **Win rate %** | [X]% | [X]% | [+/-]% |
| **Avg days to close** | [X] | [X] | [+/-] |
| **Pipeline value trend** | [UP/DOWN] | [UP/DOWN] | — |

## Source performance summary

| Source | Total deals | Won | Lost | Win rate |
|--------|-------------|-----|------|----------|
| [Top source] | [COUNT] | [COUNT] | [COUNT] | [X]% |

## Key notes
- [Best performing source this week]
- [Source to prioritize or deprioritize]
- [Pipeline health assessment]
```

---

## Weekly report definitions

- **Active deals:** `All Sales Status` = `Active`
- **Deals won:** `All Sales Status` = `Won` (or equivalent final positive status)
- **Deals lost:** `All Sales Status` = `Lost` (or equivalent negative status)
- **Win rate %:** deals won / (deals won + deals lost) × 100
- **Avg days to close:** (All Sales End Date - All Sales Start Date) average
- **Source performance:** Count by `HS Attribution`, split by won/lost using `All Sales Status`

---

## Important notes
- Focus on All Sales Status, not HS Deal Stage
- Only track deals that became All Sales records
- Use your Account Manager filter if tracking personal pipeline
