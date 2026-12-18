# Partner MDF Impact Dashboard

**A self-updating dashboard that shows what partner events cost and the pipeline and closed-won revenue they drive. Built by Susan Haigh while running the partner program at Miro.**

> **Demo data:** every partner, event, company, person and dollar figure on this page is fictional. The structure, wording, design and logic match the real dashboard used by Miro's partner team.

**[View the live demo →](https://susanhaigh.github.io/partner-mdf-impact-dashboard/)**

<!-- Add a screenshot of the demo here: drag an image into the GitHub editor, or save it as screenshot.png in the repo and use ![Dashboard screenshot](screenshot.png) -->

---

## The problem

Miro funds partner-led events (workshops, executive dinners, conferences) through a marketing development funds (MDF) program. Before this dashboard:

- Spend lived in one tracker, pipeline lived in Salesforce, and approvals lived in Slack threads. Nobody had one view of cost vs. impact.
- Reporting was manual and went stale quickly.
- It was hard to tell which events were worth funding again, and which partners needed follow-up on open opportunities.

## What I built

One trusted page for channel account managers (CAMs), the partner team and leadership, plus the automation that keeps it current.

**The dashboard**
- **At a glance:** budget, committed, spent, money left, events held and planned, sourced pipeline, accelerated pipeline and closed-won.
- **What the data says:** a findings deck that calls out high-impact vs. low-impact events and why.
- **Each event:** a card per event with results, attendees, companies in the room and a suggested next move for the CAM.
- **Who comes:** attendees by industry, including recognizable names.
- **Breakdowns** by event format, partner, region and lead source, plus a projection of what future funding could return.
- **FAQ and method notes,** so anyone can understand how each number is calculated.

**The weekly automation**

| Step | What happens |
|---|---|
| 1 | New funding approvals posted in Slack (a thread reply "Approved $X" plus a ✅) are recorded in the funding sheet automatically, including the platform fee. |
| 2 | Pipeline and closed-won data are pulled from Salesforce (via Looker) and the data files are rebuilt. |
| 3 | The dashboard is republished to the same link, so bookmarks never break. |
| 4 | A summary is posted to the team's Slack channel. |
| 5 | I get a direct message: "worked," or exactly what failed and how to fix it. |

On each event's date, a scheduled "good luck" message goes to the CAM and the regional sales leads with the partner's goals and the attendee-list deadline.

## Design decisions

- **Sourced and accelerated pipeline are never added together.** They measure different things, and blending them would overstate impact.
- **Unclear data is flagged, not guessed.** An ambiguous approval goes into the weekly status message instead of the sheet.
- **Publishing is held if the data looks broken,** and big week-over-week moves are flagged for review.
- **Safe-change rules:** back up before every change, one change at a time, test by DM before anything reaches the team, and keep a change log.
- **Written for non-technical readers:** plain-language findings and a FAQ instead of a raw BI report.

## Results

- **Proved the program's ROI:** the program returns 8× its investment on partner-sourced deals and 15× on partner-accelerated deals, the evidence behind leadership's plan to triple the 2027 MDF budget.
- **One view of the whole program:** tracks 50+ partner-funded events across EMEA, AMER and APAC, with 1,000+ attendees from 600+ companies tied to Salesforce pipeline and closed-won.
- **Replaced manual reporting:** no more messy BI reports or chasing account managers for closed-won updates. The page refreshes itself every Monday, including approvals from Slack.
- **Decisions built on accurate data:** the "where to invest / where to watch / where to fix" view guides funding and follow-up, and pressure-testing caught a region-mapping error that had made one region look like it was underperforming.

## What I learned

Built with no technical background: this was my first time using Terminal, GitHub and Claude Code.

1. **Start with the decision, not the dashboard.** The question "where should future MDF funding go?" shaped everything on the page.
2. **Think in chat, build in code.** I worked out strategy in Claude chat, then gave the final direction to Claude Code.
3. **Write the rules down once.** A rules file holds what never changes, and a status file lets each session pick up where the last one left off.
4. **Give feedback in small batches.** Design, then copy, then data worked far better than one giant spec.
5. **Pressure-test the numbers with the people closest to the work.** Some "performance problems" turned out to be measurement problems.
6. **Back up before every change.**

## How it was built

- **Claude Code** for building the page, the data pipeline and the weekly refresh job
- **Salesforce data via Looker** for pipeline and closed-won
- **Slack** for approvals, the weekly post and status messages
- **Scheduled tasks** for publishing, posting and event-day messages
- A single self-contained HTML page with inline SVG charts and no external dependencies

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The dashboard with fictional data. Open it in any browser. |
| `src/data.fictional.json` | The fictional dataset the page is built from. |

---

*Susan Haigh · [LinkedIn](https://www.linkedin.com/in/susanhaighprofile/)*
