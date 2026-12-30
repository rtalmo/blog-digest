---
title: "\u30d8\u30c3\u30c9\u30ec\u30b9\u6642\u4ee3\u306e\u30b1\u30fc\u30b9\u5bfe\u5fdc\u3092\u652f\u3048\u308b AI \u30cf\u30fc\u30cd\u30b9\u8a2d\u8a08\u5165\u9580"
url: https://developer.salesforce.com/blogs/2026/12/jp-ai-harness-for-case-handling
source: dev
date: 2026-12-29
authors: ["odasho"]
topics: ["Agentforce & AI", "Integration & APIs", "Security & Admin"]
---

- Artemis Studio is a hackathon prototype (not a shipped Salesforce feature) in which a Chrome extension panel on a Service Cloud case talks to a local Python/FastAPI server that drives an AI agent through Salesforce CLI, REST API, and MCP, using the operator's own user permissions and no org-side Apex or Flows.
- The core design is a harness: the server, not the model, decides which tools count as writes, and any write (posting to a case feed, updating a record, sending to Slack) pauses behind an approval card that shows the body or before/after values until a human approves.
- The harness routes operations by org: the case org and the verification org are tracked separately, so case-feed posts always go to the case org even when the verification org is switched.
- Log-search output runs in a read-only subagent that returns only a summary, which keeps the main context small, and the author moved from the Claude Code CLI to the Anthropic SDK to cut first-response latency to about 1-2 seconds and to own the tool-execution loop.
- The author lists five production gaps: per-tool write declarations instead of name-verb heuristics, allowlists for CLI commands, data-handling and audit logging, prompt-injection guardrails, and per-user Headless Toolkit App authorization, with a later plan to move to Salesforce's hosted MCP servers (pricing and availability may change).

## Links
- **外部の AI エージェントを Salesforce につなぐ新しい手順：Headless Toolkit App でエージェントを登録する** [other]: 外部の AI エージェントを Salesforce につなぐ手順が、Headless Toolkit App でのエージェント登録に変わりました。Developer Edition で、組織の準備から登録、スコープでのアクセス制限、Grok からの接続と動作確認までを紹介します。  
  https://developer.salesforce.com/jpblogs/2026/12/headless-toolkit-app-agent-identity-jp
- **Salesforce Hosted MCP Servers** [docs]: Give AI agents a secure, governed way to interact with Salesforce data and automation using the Model Context Protocol (MCP). Any compatible AI client  
  Mentioned as "Hosted MCP Servers"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/overview

## Suggested tasks
- [ ] Prototype a per-tool write-vs-read declaration plus approval gate for one MCP tool in a scratch org, and test that a denied call sends no write (M)
- [ ] Read the Headless Toolkit App agent registration docs and map which permissions a user-scoped agent would inherit in a scratch org (S)
- [ ] Connect to a Salesforce Hosted MCP Server from an MCP client against a sandbox and list the tools it exposes, noting which are read-only (M)
