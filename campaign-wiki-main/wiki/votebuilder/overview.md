---
title: "VoteBuilder / VAN — System Overview"
category: votebuilder
tags: [van, votebuilder, smartvan, ngpvan, navigation, my-campaign, my-voters]
created: 2026-05-16
updated: 2026-05-16
sources: 1
---

# VoteBuilder / VAN — System Overview

VAN (Voter Activation Network), also called VoteBuilder or SmartVAN, is the core platform for voter file access, field organizing, and volunteer management. Access is granted through committee accounts administered by state parties.

## Two sides of VAN

**My Voters** — The voter file. Contains all registered voters in your jurisdiction. Used for searching, targeting, and list-building. Read-only voter records.

**My Campaign** — Campaign-specific workspace. Houses volunteer management tools, events, and contact records you have added or copied from My Voters. You can move voter profiles into My Campaign and create volunteer profiles.

## Main Menu sections

| Section | What's here |
|---------|-------------|
| **Notifications** | Exported reports, lists, call sheets ready for download; Follow Ups; Contacts over Contribution Limit |
| **Admin Menu** | Database settings, user management, user profiles |
| **Quick Look Up** | Fast search by basic contact info; add new contacts |
| **Lists** | Create a List, Folders, saved lists |
| **Canvassing** | MiniVAN, Canvass Results (by county; filter by Input Type, Contact Type) |
| **Report Manager** | Analytics Dashboard, Report Manager (Contributions, Disbursements, Online Activities, Counts & Crosstabs) |
| **Load Data** | Quick Mark, Script View, Grid View, Form View |
| **Disclosure** | Cycles, Limits, Disclosure Center for Federal/State filings |
| **Fundraising** | Call Time Management |
| **Digital Engagement** | Digital Ad Plans, Online Actions, Targeted Emails |
| **Events** | Create and manage events, participant lists |
| **Quick Tasks** | Relationships (link user account to a contact record) |

## Voter Contact Dashboard

The Voter Contact dashboard gives organizers a quick overview of all tools and activity. What a user sees depends on their User Profile and security functions.

**Cards on the dashboard:**
- **Contact Voters** — Links to Create a List, Load a List, My List, Make Calls, Manage Turf
- **Track Activity** — Links to reports and data entry options
- **Recent Contacts** — Last 20 contact records accessed
- **Events** — Followed events grouped by Today / Upcoming / Past (up to 5 per group)
- **Phone Banks** — Assigned phone banks; calls made in last 30 days (Total Calls, Contact Rate, Days Since Last Call)
- **Distributed Canvasses** — Last 10 distributed canvasses; link to create new
- **Tips** — Links to help documentation

**Security function notes:**
- Volunteer Management Admin or Vol Mgmt + Contact Voters Settings needed to administer dashboard pages
- View Events / Create and Edit Events / Schedule for Events controls what appears in the Events card
- Phone Banks card appears only if user has at least one active assigned VPB or has Make Virtual Phone Bank Calls security function

## Key concepts

- **Committee** — The organizational unit within VAN. Users belong to committees; permissions are set at the committee level. Multi-committee setups allow data sharing between committees.
- **User Profile** — Defines which features and security functions a user can access. Created by administrators.
- **MFA** — Multi-factor authentication supported. ActionID used for single sign-on across VAN and OpenVPB.

## Related pages

- [[votebuilder/create-a-list]] — How to build voter and contact lists
- [[canvassing/minivan-overview]] — MiniVAN mobile canvassing app
- [[voter-interaction/virtual-phone-bank]] — Virtual Phone Bank
- [[entities/ngpvan]] — About NGP VAN / Bonterra
