---
title: "Builder Central \u3092 Developer Edition \u3067\u8a66\u3059\uff1a\u65e5\u672c\u8a9e\u306e\u30d7\u30ed\u30f3\u30d7\u30c8\u304b\u3089\u30a2\u30d7\u30ea\u3092\u4f5c\u308b\u6d41\u308c"
url: https://developer.salesforce.com/blogs/2026/12/builder-central-developer-edition-jp
source: dev
date: 2026-12-19
authors: ["Hiroyuki Inaba"]
topics: ["Agentforce & AI", "Flow & Automation", "Security & Admin"]
---

- Builder Central reached general availability in December 2026 as a no-code AI workspace that turns natural-language prompts (including Japanese) into metadata such as custom objects and fields, Lightning pages, flows, permission sets, and Agentforce agents.
- The workflow is describe, review a generated plan.md (with OVERVIEW, CORE FEATURES, and NON-GOALS sections), build, inspect the result in a three-pane explorer, then deploy; deployment to the org happens only after you approve.
- Setup in a Developer Edition requires assigning the Builder Central access permission set and accepting terms, and enabling the optional metadata-experts MCP server improves metadata accuracy. Developer Edition is treated as production, so some features are unavailable, and Sandboxes are recommended for full testing.
- The demo builds a Feature Request app with five fields, a record-triggered fast-update flow that fills Completion Date when Status becomes Completed, and a permission set; the flow stayed in Draft until explicitly activated through chat, and the author notes generated output must be verified.
- Builder Central is positioned alongside Flow Builder, Agentforce Builder, Agentforce Vibes, and Setup with Agentforce, and is free up to a daily limit, with Flex Credits or Unmetered plans needed beyond that.

## Links
- **Salesforce Builder Central** [other]: Explore Builder Central, the agent-powered workspace to build apps and agents, configure orgs, and deploy solutions across Agentforce 360.  
  Mentioned as "Salesforce Builder Central（製品ページ）"  
  https://www.salesforce.com/headless/builder/
- **Build apps by describing them: conversational app creator** [trailhead]: Builder Central lets admins and builders describe an app in plain language and get a full plan and preview. This conversational app creator generates objects, pages  
  Mentioned as "Trailhead: Builder Central Quick Look"  
  https://trailhead.salesforce.com/content/learn/modules/builder-central-quick-look/get-to-know-builder-central
- **Builder Central: The Ultimate Salesforce AI Development Hub** [other]: Introducing the all-in-one workspace to build, configure, and deploy agents, apps, and experiences on Salesforce.  
  Mentioned as "Introducing Builder Central: The No Code AI Workspace for Salesforce"  
  https://www.salesforce.com/blog/builder-central-ai-development/
- **AI Tools for Salesforce Admins and Developers** [other]: Salesforce admins and developers can now build apps and agents with AI, grounded in your org’s data and permissions.  
  Mentioned as "From Clicks to Code: AI-Powered Building for Salesforce Admins and Developers（Salesforce ブログ）"  
  https://www.salesforce.com/blog/ai-building-tools-salesforce-admins-developers/
- **Streamline Your Path to Production with Builder Central - Salesforce Admins** [other]: Get started with Builder Central and learn more about how it keeps your organization safe, helps you move quickly, and build faster.  
  Mentioned as "Streamline Your Path to Production with Builder Central（Salesforce Admins ブログ）"  
  https://admin.salesforce.com/blog/2026/streamline-your-path-to-production-with-builder-central
- **Get Started with Builder Central（Salesforce ヘルプ）** [docs]: no description available  
  https://help.salesforce.com/s/articleView?language=en_US&id=platform.builder_central_overview
- **Metadata Experts MCP Server** [docs]: :::note Available in: Production, Developer, sandbox, and scratch orgs that have MCPService permission enabled. :::  
  Mentioned as "Metadata Experts MCP Server（Agentforce Vibes Developer Guide）"  
  https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-mdexperts.html

## Suggested tasks
- [ ] Rebuild the post's Feature Request app in a Developer Edition or sandbox and verify the Completion Date flow fires only after activation (S)
- [ ] Audit the permission set and flow activation state that Builder Central generates against your org's security model before deploying to production (M)
