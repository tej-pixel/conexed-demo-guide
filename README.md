# ConexED — Demo Guide

Internal Salesforce AE playbook for walking a prospect through the ConexED higher-ed Sales Cloud POC.

**Live:** https://tej-pixel.github.io/conexed-demo-guide/

## What's in here

- `index.html` — 7-step demo guide with screenshots, click paths, talking points, an interactive deal-anatomy walkthrough, an automation reference, and an objection-handling appendix
- `screenshots/` — full captures from the live trial org against seeded demo data

## Build context

- Higher-education institutional sales (ConexED, migrating sales + renewal management off HubSpot): Account = institution, Opportunity = institutional deal, three record types (New Business / Renewal / Expansion)
- Sales Path: **Qualification → Proposal → Negotiation → Closed**
- Custom fields: Opportunity (Institution Type, Student Enrollment Impact, Budget Confirmed, Renewal, Contract End Date, Renewal Risk formula, Activity Count, Days in Stage, Stage Entry Date, Semester Close Target, Deal Source, Last Activity Date), Lead (Institution Type, Student Population), Account (Institution Type, Total Enrolled Students)
- 5 flows (Stage Change Task, Task → Activity Count, Closed-Won → Create Renewal, Renewal Risk Alert daily, Renewal 90-Day Window daily) · 6 list views · 8 reports + the ConexED Sales Executive Command Center dashboard
- Seeded demo data: 8 higher-ed institutions, 21 opportunities across every stage and record type, renewals with live risk scores
- Hero institution for the demo narrative: **Summit State University**

Built by SaaScend.
