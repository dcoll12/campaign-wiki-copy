---
title: "How to Canvass with MiniVAN"
category: canvassing
tags: [minivan, canvassing, field, doors, scripts, survey-questions]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# How to Canvass with MiniVAN

Step-by-step guide to door-to-door canvassing using the MiniVAN mobile app.

## Before heading out

- Organizer must cut turf or create a distributed contacts universe first
- All canvassers must download the MiniVAN app (iOS or Android)
- Canvassers create an **ActionID** account for login (or use a **Daily Access Code** if the committee uses DACs)
- Optional: organizer sends list numbers directly to canvasser accounts via Turf Manager

## Downloading your list

1. Log into MiniVAN.
2. Enter the **list number** given by your organizer.
3. The app downloads the turf and displays a map of assigned households.

**Toolbar options after loading a list:**
- **My List** — Current canvass map and list
- **Next Door** — Route optimization (closest to farthest from current location)
- **Progress** — View team-wide progress
- **Menu** — Manual sync, download a new list, help

To switch lists: Menu > Download a New List. **Sync your progress before switching lists.**

## Map view

- Default view. Pins represent addresses.
- Tap a pin to see address details and a person icon per resident.
- Apartment buildings show a building icon with unit count.
- **Team canvassing:** red icon on address box shows if another canvasser has already been there.
- **Voted icon** appears if someone in the household has already voted.
- Upper-right map controls: switch Satellite/Map, recenter/zoom out.

## List view

- Swipe to pull the list over the map.
- Toggle between **Household** view (sorted by street name) and **People** view.
- Same voted and team-canvassed indicators as map view.
- Tap an address to see residents; tap a name to open script.

## Filtering and searching

- Use **Filters** to narrow by odd/even addresses (useful for team canvassing to avoid duplication) or toggle **Not Contacted** to show only uncontacted households.
- Use **Search** to find a specific person or address.
- Use **Add Person** icon to add someone not on the list — searches the voter file first; creates a new contact if not found.

## Planning your walk route

- **Next Door** tab orders doors by distance from your current location (closest first).
- **Optimize My Route** plots the best walking or driving path automatically.
- Settings in Next Door: Satellite/Map toggle, include/exclude already-canvassed doors, miles/kilometers, walking/driving mode.

## Recording results

### Not home
- Swipe right on an address or person, or press and hold, to mark **NH** (not home) without opening the full script.

### At the door
1. Tap the person's name to open the script.
2. Follow the script; mark answers to survey questions.
3. If multiple scripts available, select **Change Script**.
4. Toggle descriptive script text on/off if you just want to enter results.

### Can't reach
- Select **I Couldn't Reach this Person** and mark the reason.

### Additional details
- **Details tab** — Add or delete phone numbers or email addresses.
- **Notes tab** — Add conversation notes.
- **History tab** — View previous canvass results, survey responses, activist codes from prior contacts.

## Canvass result codes that affect records

| Result code | Effect on record |
|-------------|-----------------|
| Deceased | Marks person as deceased |
| Moved | Marks primary/voting address as bad |
| Wrong Number / Not at This Number | Marks preferred phone number as bad |
| Disconnected | Marks preferred phone number as bad |
| Do Not Call | Sets No Call suppression flag |
| Do Not Walk | Sets No Walk suppression flag |

*Use these codes with caution — they affect the voter file for all users.*

## Syncing data

- **Auto-sync is on by default.** Only administrators can disable it.
- Results commit automatically on sync.
- Works offline during canvass; stores results locally; syncs when data connection is restored.
- Manual sync available via the sync icon in the Menu.

## Team canvassing

Two canvassers enter the same list number to share a turf. The app shows when the other canvasser has already visited an address.

## At the end of the shift

- Follow the Mobilize prompt (if enabled) to sign up for the next shift.
- Organizer should review auto-committed data and use the **rollback tool** if errors occurred.

## Related pages

- [[canvassing/minivan-overview]] — MiniVAN overview
- [[canvassing/turf-cutter]] — Cutting turf before the canvass
- [[canvassing/minivan-best-practices]] — Organizing and logistics best practices
- [[canvassing/canvass-results]] — Reviewing and reporting on canvass results
- [[voter-interaction/scripts]] — Creating scripts for MiniVAN
- [[voter-interaction/survey-questions]] — Creating survey questions
