---
title: "Scripts — Creating and Using Canvass and Phone Bank Scripts"
category: voter-interaction
tags: [scripts, canvassing, phone-bank, minivan, vpb, survey-questions, activist-codes]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Scripts — Creating and Using Canvass and Phone Bank Scripts

Scripts provide structured messaging and questions for canvassers and phone bankers. They are required for MiniVAN turfs (list number generation) and Virtual Phone Banks.

## Before creating a script

- Create your **Activist Codes** first (labels to track contact engagement)
- Create your **Survey Questions** first (questions to gather voter responses)

## Two script types

| Type | Description | Supported by |
|------|-------------|-------------|
| **Linear** | Simple, straightforward sequence; no branching | MiniVAN, VPB, OpenVPB, paper canvassing packets |
| **Branched** | Conditional logic — directs canvassers to different questions or talking points based on responses | MiniVAN, OpenVPB (not standard VPB) |

**Turf Cutter note:** Turf Cutter only accepts linear scripts. To use a branched script in MiniVAN, the MiniVAN Campaign script setting handles it. If you need a linear version of a branched script, edit it, change the script type to linear, give it an alternative name, and choose **Save As**.

## Creating a script

1. Search **Scripts** in the Sidebar.
2. Select **Scripts > Add New Script**.
3. Fill in script details including Name and Database (which database the script will be used in).
4. If in a multi-committee setup: scripts can only be edited in the Owner Committee where they were created.

## Script elements

Elements are conversation components added one at a time:
- **Text** — Suggested language for messaging, introductions, transitions, goodbyes
- **Survey Questions** — Choose from previously created questions
- **Activist Codes** — Choose from previously created codes

Elements appear in **Script Preview**. Reorder by hovering over the lines to the left of each element. Delete or edit, then Save.

## Building a branched script

1. Add all script elements first (you can rearrange later).
2. For each element, use the **branch icon** (right side) to set which element comes next.
3. For Survey Questions and Activist Codes, a branch icon appears beside each possible response — connect each response to its next step.
4. Select **End** at the conclusion of conversations.
5. All elements must branch or end before you can save.

In MiniVAN, the app naturally leads canvassers through branches. In OpenVPB, volunteers select the response they received and the app navigates to the next step.

## Canvass result options

For both script types, add more **Canvass Result Options** (e.g., additional not-home result types).

**Use caution** with terminal result types: Moved, Wrong Number, Deceased, Do Not Email, Do Not Call, Do Not Walk. These mark contact information as bad system-wide.

## Multi-script setup (OpenVPB)

In Open Virtual Phone Bank, you can set:
- A default script + up to 4 alternate scripts
- Scripts directed to different contacts based on Target or Subgroup

## Sharing scripts

In multi-committee setups, use the **Committee Access** selector to share a script with other committees. Scripts can only be edited in their Owner Committee.

To share across databases (My Voters / My Campaign), use the **Other Databases** section.

## Spanish language scripts

Create a Spanish version of your script. It displays automatically when a canvasser's browser is set to Spanish. A Spanish translation tool is provided.

## Retiring scripts

Change Status to **Inactive** or **Archived** at the end of a campaign or canvass to prevent confusion between old and new scripts.

Scripts > open script > find Status on Script Details page > select new status > Save.

## Related pages

- [[voter-interaction/survey-questions]] — Creating survey questions for use in scripts
- [[voter-interaction/activist-codes]] — Creating activist codes for use in scripts
- [[canvassing/turf-cutter]] — Scripts are required for generating MiniVAN list numbers
- [[voter-interaction/virtual-phone-bank]] — Using scripts in VPB
