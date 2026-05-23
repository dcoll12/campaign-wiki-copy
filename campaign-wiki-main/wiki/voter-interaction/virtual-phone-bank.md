---
title: "Virtual Phone Bank (VPB)"
category: voter-interaction
tags: [vpb, virtual-phone-bank, phone-banking, openvpb, vpb-connect, scripts, volunteers]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# Virtual Phone Bank (VPB)

Virtual Phone Bank is VAN's free tool for organized phone outreach. Callers can make calls from anywhere using their own device. It is an **organizing tool** — not designed for fundraising, and not recommended for contacting businesses.

## Three access models

| Model | Who uses it | Login method | Script support |
|-------|-------------|-------------|----------------|
| **Assigned VPB** | Staff and regular volunteers with VAN accounts | Log in via Voter Contact or Volunteer Management dashboard | Linear scripts only |
| **Log in with a code** | Trusted volunteers with VAN accounts | Enter phone bank code | Linear scripts only |
| **Open Virtual Phone Bank (OpenVPB)** | Large-scale volunteer efforts; no VAN account needed | ActionID at openvpb.com + phone bank code | Linear and branched scripts; up to 5 scripts (1 default + 4 alternates) |

## Setting up a phone bank

### Step 1: Create a list

Use **Create a List** to build your call universe. Key filters:
- **Phones dropdown** — limit to contacts with phone numbers; choose Phone Type (Home, Cell, etc.); Preferred phones only option (only Home and Cell can be "preferred")
- **Suppressions** — exclude Do Not Call; optionally exclude early voters
- **Preview My Results** to check contact/phone counts before running the search

After running, **Total Phones** and **Best Phones** appear at the top of My List. Adjust with Edit Search if needed.

### Step 2: Open the phone bank setup

From My List: **Calls > Virtual Phone Bank (VPB)**. Or access directly from the VPB list page.

Choose: **static list** (fixed universe) or **saved search** (dynamic, updates each time phone bank is opened).

### Step 3: Configure VPB Details

- **Script** — Linear scripts for VPB/assigned access; linear or branched for OpenVPB
- **Start and End Date** — Period during which callers can access the phone bank. Outside this window, callers see "Inactive" message.
- **Publish to openvpb.com** — Toggle on to enable OpenVPB access. Default is Not Visible on openvpb.com. If not toggled, callers with a code cannot see the phone bank at openvpb.com.

### Step 4: Configure optional settings

**Teams and Divisions** (OpenVPB)
- Require callers to set a Team and Division before beginning.
- Enables tracking and reporting by group: "Which team made the most contacts?"

**Events** (optional)
- Give callers ability to schedule people for events.
- Filter by Event Date, Role, Type, Status (up to one week range).

**Additional Settings:**

| Setting | Purpose |
|---------|---------|
| **Daily Availability** | Limit calling hours each day |
| **Time Limit** | Cap total session length per caller (VPB only) |
| **Contact Limit** | Cap number of attempted or successful calls per session (VPB only) |
| **Repeat** | Allow callers to restart after hitting time/contact limit |
| **Distribute Contacts** | Prompt caller to enter their zip code; serve contacts in that zip first |
| **Householding** | Group contacts sharing a primary phone number |
| **Alternate Numbers** | Allow callers to try multiple numbers per contact; or restrict to preferred only |
| **Skipping** | Allow callers to skip people or households |
| **Exclude Early/Absentee Voters** | Exclude people who have already voted (My Voters phone banks only) |

**Display Settings** — Control what caller sees:
- Designated Contact info (volunteer support contact)
- Basic Demographics
- Contact & Location Information (read-only)
- Editable Contact Details
- Additional Contact Details (read-only)

**Progress Bar** (VPB in-app only; not OpenVPB) — Shows calls made vs. contact limit or total contacts.

## Viewing results

| Report | What it shows |
|--------|--------------|
| Phone Contact History Report | Individual call histories |
| Phone Number Report | Phone number-level data |
| Survey Response Report | Survey answers collected during calls |
| Virtual Phone Bank Report | Phone bank-level summary |
| Canvass Results (filter: Input Type = Virtual Phone Bank) | Contact instances for this phone bank |

## VPB Connect

VPB Connect is a browser-based dialer that allows OpenVPB volunteers to dial numbers directly from their browser without a separate phone. Simplifies the calling process. See sources catalog for setup articles.

## Tips

- Calculate needed phone numbers using: (target contacts per session × number of sessions × number of callers).
- Use a Saved Search (not a static list) if the list needs to stay current.
- For large-scale GOTV efforts, OpenVPB eliminates the need to create individual user accounts.

## Related pages

- [[voter-interaction/scripts]] — Creating scripts for VPB
- [[voter-interaction/survey-questions]] — Survey questions used in phone bank scripts
- [[canvassing/canvass-results]] — Canvass results reports (filter by VPB)
- [[votebuilder/create-a-list]] — Building the call universe
- [[canvassing/gotv]] — GOTV phone banking strategy
