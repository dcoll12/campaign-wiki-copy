---
title: "Turf Cutter and Turf Manager"
category: canvassing
tags: [turf, turf-cutter, turf-manager, minivan, canvassing, field]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Turf Cutter and Turf Manager

Turf Cutter is VAN's map-based tool for segmenting a canvass universe into geographically manageable packets. Turf Manager tracks and manages your cuts.

## Three ways to cut turf

| Method | Best for | Key advantages | Key disadvantages |
|--------|----------|----------------|-------------------|
| **Manual** | Precise cuts in complex areas | Gold standard; accounts for barriers and variable density; unique list numbers; supports team canvassing | Most time-consuming; requires training |
| **Auto-cut** | Faster setup for simpler areas | Automatic based on # of turfs or addresses per turf; unique list numbers; supports team canvassing | May need adjustment for major roads and geographic barriers |
| **Distributed Contacts** | Autonomous volunteers; no-launch canvassing | No cutting required; one list number; assigns nearest doors within radius | Volunteers don't know location in advance; no team canvassing; harder to track remaining doors |

## How to use Turf Cutter

### Prerequisites

- Run a Create a List search and load it to **My List**
- Works best with ≤10,000 people (≤5,000 doors); split larger lists first
- Prepare your script (Turf Cutter requires a script to generate list numbers; must be a linear script or a linear version of your branched script)

### Cutting turf manually

1. From My List, click **Cut Turf** at the top of the list page.
2. Turf Cutter opens: a map with dots representing addresses.
3. Click dots to see address details. Switch to Satellite view for layout context.
4. Click on the map to drop pins; connect pins to form a boundary. Close by clicking back on the first pin.
5. Boundaries should not overlap.
6. Color-coded legend tallies addresses captured in each boundary.
7. Hover over a turf entry in the legend to: auto-cut further, zoom in, or delete.
8. Click **Save and Finish**.

### Auto-cutting

Find the polygon tool in Turf Cutter and select **auto-cut**. Set number of turfs or addresses per turf.

## Generating list numbers

1. Search for **My Turfs** in the Sidebar to open Turf Manager.
2. Turfs are grouped by **Map Region**.
3. Check the box next to a bolded row (selects all turfs in a map region).
4. Select **Generate List Number** from the Quick Action dropdown.
5. Set:
   - **Report Format** — fields to print on canvass walk sheet
   - **Script** — must be a linear script; in MiniVAN the MiniVAN Campaign script type is used
   - **Contacted How**

List numbers expire after **30 days**.

## Other actions from Turf Manager (Quick Actions)

| Action | What it does |
|--------|-------------|
| **Print for MiniVAN** | Creates a PDF with paper packets + map + list number per turf |
| **Send to MiniVAN** | Sends list numbers directly to individual user accounts |
| **Print** | Prints offline canvass packets (paper; no app needed) |
| **Refresh Map Region** | Updates turf with latest list data (see below) |

## Best practices for turf cutting

- **Avoid major road crossings** where possible — safety and time efficiency
- **Watch for natural barriers** (waterways, fields, mountains) — canvassers can't always cross them
- **Keep doors close together** — canvassers shouldn't walk more than a block between doors
- **Door count per turf** — 15–25 doors per hour is a reasonable estimate depending on script length, volunteer experience, and density
- **Avoid overlap** between turf boundaries

## When to refresh turf

Refresh turf to give canvassers the most up-to-date list information:
- After packets are fully knocked
- Before revisiting an area
- When taking a second pass through the same list
- After an early voting data upload
- After a significant universe change
- On the Monday of GOTV weekend

**How:** From My Turfs, select the Map Region > click **Refresh Map Region**. Or, from Folders/Turf Manager, select map regions > click **Refresh**. Refreshed regions go into the MiniVAN Queue.

## Related pages

- [[canvassing/minivan-overview]] — MiniVAN overview and standard workflow
- [[canvassing/minivan-canvassing]] — Canvassing with MiniVAN
- [[canvassing/minivan-best-practices]] — Organizing best practices
- [[votebuilder/create-a-list]] — Building the universe before cutting turf
- [[voter-interaction/scripts]] — Creating scripts for use in turf generation
