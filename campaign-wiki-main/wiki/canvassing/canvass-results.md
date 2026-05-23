---
title: "Canvass Results — Tracking and Reporting"
category: canvassing
tags: [canvass-results, reporting, survey-questions, minivan, phone-bank]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Canvass Results — Tracking and Reporting

Canvass Results counts **instances of voter contact**, not unique voters. It is accessed through Report Manager.

## Key distinction: what each tool counts

| Tool | Counts | Suppressions |
|------|--------|-------------|
| **Create a List** | Unique people (most recent survey response per question) | Suppressions applied (deceased, DNC, etc.) |
| **Canvass Results** | Instances of contact (same voter contacted 3x = 3 results) | No automatic suppressions |
| **Counts & Crosstabs** | Unique people (like Create a List) | Suppressions removed; includes suppressed individuals for analytics purposes |

A canvass result is created for a voter whenever they respond to a Survey Question as part of a script during canvassing or phone banking.

## Canvassing Summary page

**Filters available:**

| Parameter | Description |
|-----------|-------------|
| Date | Select a date range |
| Committee | Select which committee's data to view |
| Input Type | Auto-generated based on tool used (MiniVAN, VPB, etc.) |
| Contact Type | How the voter was contacted |
| Targets | Filter to a specific target universe |
| Filter | Filter by My List or any Saved List in Folders (not dynamic saved searches) |

- **Geo View** — Groups results into geographic units; can also break down by Team.
- **Export to Excel** — Exports the filtered summary data.

## Survey Question Summary

Shows responses to a specific survey question, with the same filter options as the Canvassing Summary. Filter by **Recent Response** to see latest responses only.

## Canvass Trends reports

Three reports show large-scale patterns in your canvassing data:
- Canvass Results by Hour of the Day
- Canvass Results by Day of the Week
- Canvass Results by Day and Hour

All allow downloading the underlying data.

## MiniVAN Activity Report

Found in Report Manager. Shows:
- Canvasser name
- Attempts
- Doors Knocked
- Contacts
- Contact Rate

## Canvass Results Preferences

Define which results display on the summary page. Set default filters for Geo View, Survey Questions, and Canvass Results.

## Result codes that affect records

| Code | Effect |
|------|--------|
| Deceased | Marks person as deceased |
| Moved | Marks primary/voting address as bad |
| Wrong Number / Not at This Number | Marks preferred phone as bad |
| Disconnected | Marks preferred phone as bad |
| Do Not Call | Sets No Call suppression flag |
| Do Not Walk | Sets No Walk suppression flag |

*These affect the voter file system-wide. Discuss best practices for using terminal codes with your committee before deploying them in a script.*

## Accessing results

- Individual voter canvass results appear on the **Contact History** section of the voter's record.
- Committee-wide summary: Report Manager > Canvassing reports.
- MiniVAN-specific: filter Input Type = MiniVAN in Canvass Results.
- VPB-specific: filter Input Type = Virtual Phone Bank.

## Related pages

- [[canvassing/minivan-canvassing]] — How to record results in the field
- [[voter-interaction/survey-questions]] — Creating survey questions
- [[voter-interaction/virtual-phone-bank]] — Phone bank results and reporting
- [[votebuilder/create-a-list]] — Building lists from canvass results
