---
title: "Slack \u00d7 Claude Code \u00d7 Salesforce \u3067\u4f5c\u308b\u3001AIforce \u3092\u6d3b\u7528\u3057\u305f\u696d\u52d9\u4f9d\u983c\u30fb\u8abf\u6574\u30a8\u30fc\u30b8\u30a7\u30f3\u30c8"
url: https://developer.salesforce.com/blogs/2026/12/jp-request-coordination-agent-with-slack-claude-code-salesforce
source: dev
date: 2026-12-28
authors: ["odasho"]
topics: ["Agentforce & AI", "Integration & APIs", "Flow & Automation"]
---

- The Salesforce Developers post describes "Headless Internal Coordinator," a hackathon prototype in which Slack is the entry point, Claude Code interprets requests, and Salesforce and Google Calendar handle records and scheduling.
- The team mapped each Slack thread to a single Claude Code session so that follow-up messages keep the earlier conversation context, using a Node.js app connected through Slack Socket Mode.
- Salesforce Hosted MCP Servers let Claude Code read accounts and opportunities and create request records, so the team did not need to write a custom Salesforce API client.
- A record-triggered flow publishes a platform event when a human assigns an owner, and a Node.js subscriber using the Pub/Sub API receives it and resumes the agent to create Google Calendar briefings with Salesforce and Slack links.
- The prototype ran on a local PC, so event reception stops when the machine is off; production would need server hosting, credential management, retries, and monitoring, and the post warns that Hosted MCP Server pricing and terms may change.

## Links
- **Get Started** [docs]: Salesforce Hosted MCP Servers give AI agents a secure, governed way to interact with Salesforce data and automation. Using the open  
  Mentioned as "Hosted MCP Servers: Get Started"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html
- **Pub/Sub API** [docs]: Pub/Sub API provides a single interface for publishing and subscribing to platform events, including real-time event monitoring events, and change dat  
  https://developer.salesforce.com/docs/platform/pub-sub-api/overview

## Suggested tasks
- [ ] In a scratch org, build a record-triggered flow that publishes a platform event on owner assignment, then subscribe to it with a small Pub/Sub API client (M)
- [ ] Connect a scratch org through Salesforce Hosted MCP Servers and test creating and reading a custom request record from Claude Code, noting the permission setup (S)
- [ ] Draft a server deployment plan for the event listener covering retry handling, credential storage, and monitoring, and check current Hosted MCP Server pricing (M)
