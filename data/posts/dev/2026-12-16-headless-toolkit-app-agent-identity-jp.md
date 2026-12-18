---
title: "\u5916\u90e8\u306e AI \u30a8\u30fc\u30b8\u30a7\u30f3\u30c8\u3092 Salesforce \u306b\u3064\u306a\u3050\u65b0\u3057\u3044\u624b\u9806\uff1aHeadless Toolkit App \u3067\u30a8\u30fc\u30b8\u30a7\u30f3\u30c8\u3092\u767b\u9332\u3059\u308b"
url: https://developer.salesforce.com/blogs/2026/12/headless-toolkit-app-agent-identity-jp
source: dev
date: 2026-12-16
authors: ["Hiroyuki Inaba"]
topics: ["Agentforce & AI", "Integration & APIs", "Security & Admin"]
---

- Starting December 2026, external AI agents are registered first in the Headless Toolkit App (ヘッドレスツールキット), which automatically creates the external client app that developers previously had to build by hand.
- Each registered agent gets its own Agent Identity, so its actions are recorded as performed by that agent on behalf of a user, and a permission set controls which users can approve and use it.
- Agent Access scopes allow or block create, read, edit, and delete per object on top of the connected user's own permissions; in the walkthrough, a scope that allowed only read on Opportunity caused a create attempt to fail with CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY even though the admin user had create rights.
- Existing external-client-app connections are not migrated automatically, and the post notes that beginning 2027-12-08 the org will accept MCP requests only from registered agents, with exact timing depending on contract terms.
- Limitations as of December 2026 include third-party agents only (no Agentforce agents), one scope per agent, scopes applying only to CRUD-enabled objects, a limit of 20 tool calls per 10 seconds per agent, no packaging, no custom OAuth scopes, and ChatGPT not officially supported; the walkthrough used Developer Edition, while production also needs Flex Credits, Digital Wallet, and Hosted MCP metered billing set up.

## Links
- **Salesforce Hosted MCP Server 使い始め** [other]: Salesforce Hosted MCP Serverで生成AIエージェントからSalesforceデータに安全にアクセス。外部クライアントアプリの作成、MCP Serverの有効化、クライアント設定まで初期セットアップを画像付きで解説します。  
  https://developer.salesforce.com/jpblogs/2026/04/salesforce-hosted-mcp-server-jp
- **Quickstart: Register and Scope Your Third-Party Agent** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_register_third_party_agents.htm&type=5
- **Prepare Your Org for the Headless Toolkit App** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_org_prep.htm&type=5
- **Why Register Your Third-Party Agent in the Headless Toolkit App** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_why_register_agents.htm&type=5
- **Move Existing Agents to the Headless Toolkit App** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_migrate_third_party_agents.htm&type=5
- **Connectors** [other]: Connect Grok to your tools and data sources with prebuilt connectors or bring your own custom MCP servers.  
  https://docs.grok.com/grok/connectors
- **Quickstart: Verify and Test Your Third-Party Agent** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_test_third_party_agents.htm&type=5
- **Limitations for the Headless Toolkit App** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_limitations.htm&type=5
- **Plan Your Third-Party Agent** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_plan_agent.htm&type=5
- **Register an Agent with OAuth 2.0 Web Server Flow** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_register_an_agent_web_server_flow.htm&type=5
- **Create a Scope** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_create_a_scope.htm&type=5
- **Troubleshoot Registration and Setup** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_troubleshoot_registration.htm&type=5
- **Find Your Server URL** [docs]: Each MCP client connects to a Salesforce Hosted MCP Server through a server URL. The URL format depends on your org type and on whether you connect th  
  Mentioned as "Hosted MCP Servers: Find Your Server URL"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/server-urls.html
- **Activate MCP Servers** [docs]: MCP servers are disabled in your org by default and must be enabled by an administrator before clients can connect. This is a security measure — capab  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/activate-mcp-servers.html

## Suggested tasks
- [ ] Register a test agent in the Headless Toolkit App in a Developer Edition org and confirm a scope allows Opportunity read while blocking create and edit (M)
- [ ] Inventory existing external client app connections to Salesforce MCP servers and plan re-registration before the 2027-12-08 cutoff (M)
- [ ] Estimate per-agent tool-call volume against the 20 calls per 10 seconds limit before rolling out a production agent (S)
