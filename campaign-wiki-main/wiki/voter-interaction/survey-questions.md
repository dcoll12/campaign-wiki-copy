---
title: "Survey Questions"
category: voter-interaction
tags: [survey-questions, canvassing, phone-bank, scripts, targeting, data]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Survey Questions

Survey Questions gather information from voters and supporters during canvassing, phone banking, and online engagement. Common uses: gauging candidate/issue support, identifying voter priorities, volunteer interest, issue tracking.

## Creating a survey question

Search **Survey Questions** in the Sidebar, or: Administrative Menu > Codes-Questions-Scripts > Survey Questions.

From the list page, select **New Survey Question**. Required fields (marked *):

| Field | Notes |
|-------|-------|
| **Cycle*** | Sorts questions and limits list display. Can create questions before the campaign cycle begins. |
| **Type*** | Classifies the question. Custom types require contacting Client Services. |
| **Long / Medium / Short Name*** | System uses Long Name when space allows, Medium when limited, Short when very limited. Choose names that clearly identify the question's subject. |
| **Question*** | Avoid double-barreled questions (more than one issue, one answer). Create separate questions for separate issues. |
| **Applies to** | People records, organization records, or both. |
| **Master Question** | Groups related questions under a subject umbrella. |
| **Scope** | Public or Private (see below). |
| **Status** | Active by default. Can be set to Inactive or Archived. |
| **Viewable by** | Which committees have access. |
| **Owner Committee*** | The committee that owns the question. |

## Public vs. Private scope

| Scope | Usable by | Response visibility |
|-------|-----------|---------------------|
| **Public** | All committees with access | All committees with access can view responses |
| **Private** | All committees with access | Only the committee that entered the response can view it |

If a question (Public or Private) is designated "viewable by all committees," all committees with access can view responses entered by other committees.

## After saving

Add **responses** (answer choices) after saving the question details.

In multi-committee setups, use **Committees** to grant sharing.

## Survey questions are multiple choice

- Only one response per question can be applied to a record.
- Entering a new response replaces the older one.

## Deleting survey responses

A survey response can only be deleted from a single record if ALL of the following are true:
1. The response was applied by the current user.
2. The response was created within the last 24 hours.
3. The user is logged into the same committee where the response was applied.
4. The response was applied by the same input type (e.g., canvass result).

## Searching on survey questions in Create a List

In the Survey Questions section of Create a List:
- Select a question from the dropdown
- Pick which response(s) to include or exclude

The dropdown shows active questions only. To see archived questions, click the link to open the full picker.

## Finding responses

- **Survey Question Summary View** — Report Manager > Canvassing reports > Survey Question Summary
- **Survey Response Report** — Search in the Sidebar

## Applying survey questions

Survey responses are applied to voter records through:
- MiniVAN canvassing (via scripts)
- Virtual Phone Bank (via scripts)
- Online Actions forms (automatically for form submitters)
- Manual data entry on contact records
- Bulk Upload / Bulk Apply

Each application creates an entry in the contact's **Contact History**.

## Who can edit survey question access

Users with edit permissions can add/remove Committee access to a question only if:
- The user is also a member of that committee, AND
- The user is also a member of the Master Committee, AND
- The user has permission to manage all Survey Questions system-wide

Only state administrators can create Master Survey Questions and map questions to them.

## Related pages

- [[voter-interaction/scripts]] — Adding survey questions to canvassing and phone bank scripts
- [[canvassing/canvass-results]] — Viewing survey response reports
- [[votebuilder/create-a-list]] — Searching on survey question responses to build lists
- [[voter-interaction/activist-codes]] — Related tracking mechanism for engagement status
