---
title: "Salesforce Adoption Beyond Logins: Go Where Users Work"
url: https://admin.salesforce.com/blog/2026/salesforce-adoption-beyond-logins-go-where-users-work
source: admin
date: 2026-12-17
authors: ["Kate Lessard"]
topics: ["Agentforce & AI", "Integration & APIs", "Flow & Automation"]
---

- Falling Salesforce login counts often mean user work has moved to AI assistants and messaging tools, so the post recommends diagnosing friction through user interviews and observation before running more adoption campaigns.
- Common friction points include manual tab-clicking and filtering, too many mandatory fields, overwhelming page layouts, and needing multiple objects and tabs for simple actions like logging a call or updating a deal stage.
- The post describes connecting Salesforce to Claude through MCPs, plugins, and skills, with standard skills for querying, analyzing, and updating records in plain language while respecting existing permissions; email and Slack can also be connected.
- Admins can expose custom processes such as auto-launched Flows through MCP so users can escalate a Case, change record ownership, or start a return inside the chat, and the post mentions the Headless Experience Layer (HXL) for embedding elements in widgets.
- Suggested adoption KPIs replace login counts: opportunity stage progression velocity and close-date accuracy, percentage of deals with populated Next Steps and decision-maker contacts, and reduction in manual data-entry time.

## Links
- **this blog post on Admins & AIforce** [other]: no description available  
  http://klessard@klessard-ltmj34y/
- **Kate Clicks Through It: Tour the HXL Playground** [other]: no description available  
  https://www.youtube.com/watch?v=FxeiOs8YDSo&list=PLrC_ei2_Pv0GlwxOqMYtNhInzBEQrGv2q
- **AIforce in Action: Explore Out-of-the-Box Salesforce Skills in Claude** [other]: no description available  
  https://www.youtube.com/watch?v=GzpEUvHPRdE&t=2s
- **Get Hands-on with AIforce - Salesforce Admins** [other]: Take a look around you and think about how work gets done today. It’s different from how you worked just a few years ago. Work happens everywhere now, in Claude, Slack, WhatsApp, Teams; the list is endless. As an admin, that creates a real challenge: how do you make sure your users still get the […]  
  Mentioned as "Get Hands-on with AIforce"  
  https://admin.salesforce.com/blog/2026/get-hands-on-with-aiforce
- **True to the Core Deep Dive: Multi-Framework and Headless Experience Layer** [other]: no description available  
  https://www.youtube.com/watch?v=j6ZuDp9pNeE&list=PLrC_ei2_Pv0FsMmg1_WHUoS-_27cG1eI_&index=4
- **Salesforce Admins** [other]: This is a site for Salesforce Admins to stay up to date on product updates, events, tools, and resources. Learn more about automation, app building, analytics.  
  https://admin.salesforce.com

## Suggested tasks
- [ ] Map the top 3 friction points for logging a call and updating an Opportunity stage: count clicks, tabs, and mandatory fields in a scratch org (S)
- [ ] Connect a scratch org to Claude via the Salesforce MCP and test a standard skill query and a Flow-backed action against user permissions (M)
