---
title: "How to Make Agentforce Coworker Work for Your Users"
url: https://admin.salesforce.com/blog/2026/how-to-make-agentforce-coworker-work-for-your-users
source: admin
date: 2026-12-09
authors: []
topics: ["Agentforce & AI", "Security & Admin"]
---

- Agentforce Coworker is an AI assistant accessible from Global Search that answers natural language questions about Salesforce data while respecting user permissions.
- The author recommends a lightweight rollout: identify 5 frequent user questions, test them in a demo org, verify results match manual lookups, then share with users.
- Successfully tested five sales rep scenarios: account owner/contacts lookup, open opportunities by stage, case status queries, 30-day account activity, and new leads by region.
- Coworker can suggest actions (e.g., create follow-up tasks) but requires the 'Agent Actions' toggle enabled to write records; without it, Coworker provides data for manual entry.
- Strategy emphasizes showing immediate value to users rather than broad AI training; encourage users to verify source links and ask their own questions to build adoption.

## Links
- **Meet Your Users' New AI Teammate: Introducing Agentforce Coworker - Salesforce Admins** [other]: Learn how Agentforce Coworker helps Salesforce Admins connect users to trusted context, answers, and agent-powered actions.  
  Mentioned as "how to introduce Agentforce Coworker to your users"  
  https://admin.salesforce.com/blog/2026/meet-your-users-new-ai-teammate-introducing-agentforce-coworker
- **Quick Start Guide: Enable and Use Agentforce Coworker** [trailhead]: Agentforce Coworker lets teams search, ask questions, and take action across CRM data using natural language and specialized AI agents  
  Mentioned as "Quick Start: Agentforce Coworker on Trailhead"  
  https://trailhead.salesforce.com/content/learn/modules/quick-start-agentforce-coworker
- **Salesforce Admins** [other]: This is a site for Salesforce Admins to stay up to date on product updates, events, tools, and resources. Learn more about automation, app building, analytics.  
  https://admin.salesforce.com

## Suggested tasks
- [ ] Create 5 validated Coworker prompts for your org's most-asked questions, testing each against manual lookups in a scratch org (M)
- [ ] Enable Agent Actions on Coworker and audit which user profiles/permissions can create/update records through it (S)
