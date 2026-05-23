---
title: "Codes — Understanding the VAN Codes System"
category: voter-interaction
tags: [codes, activist-codes, source-codes, tags, market-source-codes, tracking]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Codes — Understanding the VAN Codes System

VAN uses several types of codes to track supporter engagement, outreach, and program activity. Choosing the right code type is important for accurate targeting and reporting.

## Code types at a glance

| Code Type | Applied to | Hierarchical | Primary use |
|-----------|-----------|-------------|-------------|
| **Activist Codes** | Contact records | No | Tracking interest, engagement type, membership/relationship status |
| **Source Codes** | Transactions (contributions, form submissions, events) | Yes | Tracking what motivated a transaction / where it came from |
| **Extended Source Codes** | Contact records and contributions | No | Granular direct mail tracking |
| **Origin Source Codes** | Contact records | Yes | Tracking how/where a contact record originated |
| **Tags** | Contact records, events, locations | Yes | Grouping broader efforts that span multiple code types |
| **Market Source Codes** | Online form URLs (query strings) | No | Tracking which online ad channels drove form submissions |

## Activist Codes

Labels applied to contact records to track individuals who share an interest or relationship with the organization. Examples: "Volunteer," "Monthly Sustainer," "Board Member," "Environmental Issues."

- No dates — intended as a static condition (use Survey Questions for time-sensitive responses)
- Public scope: visible to all committees with access
- Private scope: only visible to the committee that applied it
- Searchable in Create a List using the Activist Code section
- Applied via: contact record, Online Actions forms, scripts (MiniVAN/VPB), Bulk Apply, Automation

See [[voter-interaction/activist-codes]] for full detail.

## Source Codes

Track where/how a contribution or action came from. Applied to transactions.

Also used as **Origin Source Codes** (a special form applied at contact record creation):
- Applied within 24 hours of record creation
- Set via Online Actions form, Bulk Upload, API, or Quick Mark
- Cannot be undone or edited after the fact
- Searchable in Create a List under Origin Source Code section

**First Contribution Code** — automatically applied to a record on the contact's first donation.

Hierarchical: can be organized in parent/child relationships for reporting rollups.

## Extended Source Codes

Used for direct mail tracking. Require initial mapping setup with Customer Support. Applied to contact records and contributions.

## Tags

Designed to span across other code types to group broader program efforts. Useful when one initiative touches multiple source codes and activist codes.

Example: A membership program might involve activist codes ("monthly sustainer," "platinum member") and source codes — a Tag ties them all together for unified reporting.

Hierarchical with no limit on count. Applied to: contact records, events, locations.

## Market Source Codes

Query strings appended to Online Actions form URLs to track which ad channels drove submissions.

Example: Two Facebook ads link to the same form with different market source codes (FacebookAd1 vs. FacebookAd2) — you can see which ad drove more form completions.

## Related pages

- [[voter-interaction/activist-codes]] — Creating and managing activist codes in detail
- [[voter-interaction/survey-questions]] — Time-stamped voter responses (distinct from codes)
- [[votebuilder/create-a-list]] — Searching on codes to build targeted lists
