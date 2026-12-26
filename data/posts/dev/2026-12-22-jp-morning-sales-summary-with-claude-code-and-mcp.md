---
title: "\u300c\u4eca\u671d\u306e\u30b5\u30de\u30ea\u30fc\u3092\u6559\u3048\u3066\u300d\u306e\u3072\u3068\u3053\u3068\u3067\u671d\u306e\u5546\u8ac7\u6e96\u5099\u3092\u81ea\u52d5\u5316\uff1aClaude Code \u304b\u3089 Salesforce\u30fbAgentforce\u30fbSlack \u3092 MCP \u3067\u3064\u306a\u3050"
url: https://developer.salesforce.com/blogs/2026/12/jp-morning-sales-summary-with-claude-code-and-mcp
source: dev
date: 2026-12-22
authors: ["odasho"]
topics: ["Agentforce & AI", "Integration & APIs"]
---

- The post builds a Claude Code morning-briefing: the prompt "今朝のサマリーを教えて" reads the user's open Opportunities, ToDos, today's events, and two recent health scores via SOQL on the standard sobject-reads MCP server, then posts a Slack Canvas.
- News comes from a custom MCP server (Sales Assistant Tools) that exposes an Agentforce Service Agent as a tool named News_Search; the agent has only a "Search the Web" action and must be pinned to a search provider with a Web_Provider variable, because it otherwise defaults to You.com.
- Auth uses an external client app with callback http://localhost:8765/callback, the mcp_api and refresh_token (offline_access) scopes, all flows off, and a named-user JWT token; activation can take up to 30 minutes. From December 2026 the post says external agents should be registered through a Headless Toolkit App instead.
- The 商談ヘルススコア (Health__c, Overall_Score__c from 1.0 to 5.0) is a custom object the author defines, not a standard Salesforce feature. Opportunities are flagged for attention when a ToDo is overdue, a close date falls within 7 days while the score is flat or falling, or the score drops from the prior snapshot.
- The SKILL.md file carries the reliability rules: Salesforce is read-only, opportunities are filtered by the running user's OwnerId, news is presented as related context rather than confirmed facts, and fetch-to-post runs in one session with no subagents. The Slack channel comes from the project CLAUDE.md, and a plain message is the fallback if Canvas creation fails.

## Links
- **外部の AI エージェントを Salesforce につなぐ新しい手順：Headless Toolkit App でエージェントを登録する** [other]: 外部の AI エージェントを Salesforce につなぐ手順が、Headless Toolkit App でのエージェント登録に変わりました。Developer Edition で、組織の準備から登録、スコープでのアクセス制限、Grok からの接続と動作確認までを紹介します。  
  Mentioned as "外部の AI エージェントを Salesforce につなぐ新しい手順：Headless Toolkit App でエージェントを登録する"  
  https://developer.salesforce.com/jpblogs/2026/12/headless-toolkit-app-agent-identity-jp
- **Salesforce Hosted MCP Server 使い始め** [other]: Salesforce Hosted MCP Serverで生成AIエージェントからSalesforceデータに安全にアクセス。外部クライアントアプリの作成、MCP Serverの有効化、クライアント設定まで初期セットアップを画像付きで解説します。  
  https://developer.salesforce.com/jpblogs/2026/04/salesforce-hosted-mcp-server-jp
- **Agentforce** [docs]: Expose Agentforce agents and Prompt Builder templates as MCP tools to allow external AI assistants to invoke Salesforce's native AI capabilities as pa  
  Mentioned as "Build Custom MCP Servers: Agentforce"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/agentforce.html
- **Set the Search Provider** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.copilot_set_search_provider_for_web_search_action.htm&language=en_US&type=5
- **Connect to Claude** [other]: Use the following instructions to connect the Slack MCP server to Claude Code or Claude Desktop.  
  Mentioned as "Connect to Claude (Slack MCP server)"  
  https://docs.slack.dev/ai/slack-mcp-server/connect-to-claude/
- **How Claude remembers your project - Claude Code Docs** [other]: Give Claude persistent instructions with CLAUDE.md or AGENTS.md files, and let Claude accumulate learnings automatically with auto memory.  
  Mentioned as "Memory"  
  https://code.claude.com/docs/en/memory

## Suggested tasks
- [ ] Prototype the Health__c score and attention-flag rules in a scratch org with sample opportunities and snapshots (M)
- [ ] Pin Web_Provider in a News Search agent preview and compare results for two keywords across providers (S)
- [ ] Check your project CLAUDE.md for the Slack posting channel and confirm the channel's topic before the skill posts (S)
