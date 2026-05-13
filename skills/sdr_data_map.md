# sdr_data_map.md — Column rules & SDR filter definitions

## Primary filter rule
Always apply HS Job = "New Meeting Booked" first. All SDR metrics are NMB-scoped unless explicitly stated otherwise.

## Stage groupings
- **Active** (You own — active work): Meeting Scheduled, Links Sent, To Reach Out, No-show
- **Monitor** (You monitor — warm pipeline): Re-engage, Check-in Needed, Search Paused
- **Lost** (You report on — lost): Closed Lost TOF, Closed Lost MOF, Closed Lost

## TOF scope
Use Termination Stage = TOF for TOF losses — not HS Deal Stage name.

## Formulas
- Show-up rate: Meeting Scheduled ÷ (Meeting Scheduled + No-show)
- NMB TOF loss rate: Closed Lost TOF NMB ÷ total NMB records

## Known quirks
- "Re-engage" and "Re-Engage" — merge these as one group

## Columns to ignore
- All Ashby, Deel, All Sales (NMB has no All Sales data)

## Usage
Start every Claude session with: "Read sdr_data_map.md. Load this export. Apply HS Job = "New Meeting Booked" as the primary filter for all SDR metrics. Flag any new HS Job values or HS Deal Stage values not in the map."