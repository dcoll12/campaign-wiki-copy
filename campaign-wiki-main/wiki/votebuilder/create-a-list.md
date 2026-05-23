---
title: "Create a List — Searching and List Building"
category: votebuilder
tags: [create-a-list, searching, lists, targeting, saved-search, export]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Create a List — Searching and List Building

Create a List is VAN's primary search tool. It builds lists of contact records based on a wide variety of criteria and is the starting point for canvassing, phone banking, email, and reporting.

## What you can do with a list

- Run reports
- Export to Excel / Google Sheets
- Run de-duplication (EveryAction and My Campaign only; not in My Voters)
- Create a Virtual Phone Bank
- Send to MiniVAN for canvassing
- Send Targeted Email (requires a Saved Search)

## How to use Create a List

1. Select **Create a List** from the Sidebar.
2. Search criteria are organized alphabetically in expandable sections. Use the star icon to add frequently used criteria to **Favorites** (appear at top).
3. Click blue field names to select multiple values from a picker.
4. Set date ranges using: Between (fixed range) | In the range of (rolling) | In the month of.
5. Use **Is empty / Is not empty** for null searches on applicable fields.
6. Use **%** as a wildcard character for partial-value searches.
7. Review the **Suppressions** section at the bottom — default suppressions are applied automatically (e.g., deceased, do not contact).
8. Click **Run Search**.

## Multi-step searches

Use **Add Step** (right column) to:
- **Add** — combine with another search
- **Remove** — exclude a group
- **Narrow** — filter within current results
- **Household** — group by household
- **Narrow by Sample** — pull a random subset (useful for control groups)

## Saving a list

| Save type | Behavior |
|-----------|----------|
| **Saved List** | Snapshot — always contains the same contacts as when saved |
| **Saved Search** | Dynamic — re-runs each time and updates results. Required for Targeted Email |

- Access your most recent search via **My List** in the sidebar.
- Access all saved lists via **My Folders**.
- Open saved searches: Create a New List > Open > select folder > Run Search.

## Counting differences between tools

| Tool | What it counts |
|------|---------------|
| Create a List | Unique people; most recent survey response per question; suppressions applied |
| Canvass Results | Instances of contact (one person contacted 3x = 3 results); no suppressions |
| Counts & Crosstabs | Unique people like Create a List, but includes suppressed individuals; used for analytics |

## Exporting a list

1. After running a search, click **Export**.
2. Choose an Export Format:
   - Standard Text, Householded Mailing List, Phone Type List, Survey Responses List, Activist Code list, Contact History List, Notes List, Tags List, and others depending on package/permissions.
3. Optionally **Customize Export** to choose specific fields.
4. Choose format: Excel or Google Sheets.
5. File appears under **Export** on the home screen / under My Export Files.

## Tips

- If a dropdown won't reset, select the blank box at the top of the dropdown.
- Free-form text boxes search on similar content, not exact matches.
- Pinned Notes can be used as search criteria (Notes section > "Include only notes that are pinned").
- After running a search, you can still add steps: My List > Edit Search.

## Related pages

- [[canvassing/turf-cutter]] — How to cut turf from a list for MiniVAN
- [[voter-interaction/virtual-phone-bank]] — How to create a phone bank from a list
- [[votebuilder/overview]] — VAN system overview
