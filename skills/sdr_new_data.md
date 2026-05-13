# sdr_new_data.md — New export validation checklist

## Baselines
- Total row count baseline: 3,953
- NMB job count baseline: 1,505 — flag if it drops
- Meeting Scheduled NMB baseline: 300
- No-show baseline: 9 (100% NMB — alert if non-NMB no-shows appear)
- Closed Lost TOF NMB baseline: 239
- Stage duplicate check: "Re-engage" vs "Re-Engage" — merge before counting
- New HS Job values? List for review — could be new roles the team is filling
- New HS Deal Stage values? Flag before dashboard update

## Usage
First step with any new CSV: "Follow sdr_new_data.md. New export attached. Previous: 3,953 rows, 1,505 NMB records, 300 Meeting Scheduled NMB, 9 No-shows. Run every check and give me pass/fail before anything else."