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
- **Identify and Protect Sensitive Data with Data Detect** [trailhead]: Data Detect identifies sensitive data across your organization using native platform scanning and intelligent pattern detection. This unit explains how to configure and  
  Mentioned as "Data Detect"  
  https://trailhead.salesforce.com/content/learn/modules/data-detect-quick-look/get-to-know-data-detect
- **Understanding Event Monitoring for Enhanced Security** [trailhead]: Explore the vital features of Event Monitoring in your organization. Learn to track user activities and secure sensitive data effectively  
  Mentioned as "Event Monitoring"  
  https://trailhead.salesforce.com/content/learn/modules/event_monitoring/event_monitoring_intro
- **What is Data Classification?** [other]: Data classification organizes data by type, sensitivity, and value. Learn how it boosts security, compliance, and efficiency with Salesforce.  
  Mentioned as "Salesforce Data Classification"  
  https://www.salesforce.com/platform/data-security/data-classification/
- **Secure Data in Sandbox Orgs** [trailhead]: Learn how to use Salesforce Data Mask to secure sensitive data in sandbox orgs. Discover the importance of data privacy and install/configure the package.  
  Mentioned as "Salesforce Data Mask"  
  https://trailhead.salesforce.com/content/learn/modules/salesforce-data-mask
- **Build Trust in Your Agents with Testing Center** [trailhead]: Discover how the Agentforce Testing Center enhances agent trust through effective testing methods. Learn to set up and run tests for reliable AI agents.  
  Mentioned as "Agentforce Testing Center"  
  https://trailhead.salesforce.com/content/learn/modules/agentforce-agent-testing
- **The Salesforce Admin's Guide to Profiles and Permissions - Salesforce Admins** [other]: User management is a major priority for Salesforce Admins. Learn the basics of profiles, permission sets, and permission set groups.  
  Mentioned as "The Salesforce admin’s guide to profiles and permissions"  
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
