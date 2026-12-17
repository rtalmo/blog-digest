---
title: "Prep Your Data for AIforce: Admin Security Audit Checklist"
url: https://admin.salesforce.com/blog/2026/prep-your-data-for-aiforce-admin-security-audit-checklist
source: admin
date: 2026-12-16
authors: ["Kate Lessard"]
topics: ["Security & Admin", "Agentforce & AI"]
---

- AIforce lets external AI models query Salesforce data model directly, so fields hidden from page layouts become reachable, which makes broad profiles, hidden-but-accessible fields, and legacy sharing rules a real exposure.
- Data classification uses Salesforce's Data Classification metadata (Public, Internal, Confidential, Restricted) to label PII and confidential fields so agents and governance tools can respect those boundaries, and Data Detect can find exposed sensitive data.
- The permissions guidance centers on the Principle of Least Privilege: revoke unnecessary "View All" and "Modify All" permissions, move from profiles to a permission-set-led model using permission set groups and muting, restrict Public Read/Write OWDs, and give each agent its own running user.
- External connections should be treated as trust boundaries: review External Client Apps, revoke expired or unused OAuth tokens, vet MCP servers via Security Center before connecting, and require per-user authentication instead of a shared admin token.
- Monitoring includes human-in-the-loop approval for high-risk agent actions, Event Monitoring or Shield to log AI queries, Agentforce Testing Center with prompt-injection scenarios, MFA enforcement (phishing-resistant for privileged users), and a pilot-first rollout.

## Links
- **Data Detect** [trailhead]: no description available  
  https://trailhead.salesforce.com/content/learn/modules/data-detect-quick-look/get-to-know-data-detect
- **Event Monitoring** [trailhead]: no description available  
  https://trailhead.salesforce.com/content/learn/modules/event_monitoring/event_monitoring_intro
- **Salesforce Data Classification** [other]: no description available  
  https://www.salesforce.com/platform/data-security/data-classification/
- **Salesforce Data Mask** [trailhead]: no description available  
  https://trailhead.salesforce.com/content/learn/modules/salesforce-data-mask
- **Agentforce Testing Center** [trailhead]: no description available  
  https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing
- **The Salesforce admin’s guide to profiles and permissions** [other]: no description available  
  https://admin.salesforce.com/blog/2026/the-salesforce-admins-guide-to-profiles-and-permissions
- **Securing Your Org: From Reactive to Proactive - Salesforce Admins** [other]: Move from reactive to proactive security in your Salesforce Org. Admins: Learn practical steps to minimize risk, manage permissions & prevent data loss.  
  Mentioned as "Securing your org: From reactive to proactive"  
  https://admin.salesforce.com/blog/2026/securing-your-org-from-reactive-to-proactive
- **Admins & AIforce: New Skills to Build** [other]: no description available  
  https://admin.salesforce.com/blog/2026/admins-aiforce-new-skills-to-build
- **AIforce in Action** [other]: no description available  
  https://www.youtube.com/playlist?list=PLKKSsXhQGU84
- **Salesforce Admins** [other]: This is a site for Salesforce Admins to stay up to date on product updates, events, tools, and resources. Learn more about automation, app building, analytics.  
  https://admin.salesforce.com

## Suggested tasks
- [ ] Audit View All/Modify All grants and connected apps in a scratch org, and list which profiles or permission sets carry them (M)
- [ ] Review External Client Apps and OAuth tokens in my org, revoke unused ones, and document which integration users hold broad API access (S)
