---
title: "Safer AI Agents with MCP, Identity, Access, and Tracing"
url: https://developer.salesforce.com/blogs/2026/12/safer-ai-agents-with-mcp-identity-access-and-tracing
source: dev
date: 2026-12-22
authors: ["Alba Rivas"]
topics: ["Agentforce & AI", "Integration & APIs", "Security & Admin"]
---

- Salesforce Hosted MCP Servers expose platform features such as the SObject Reads soqlQuery tool and custom Apex invocable actions as MCP tools, so the team doesn't host or maintain a server.
- The author compares a local Python MCP server calling the REST API (Path A) with a hosted MCP server (Path B), and both paths use OAuth 2.0 authorization code flow with PKCE so every call runs as the signed-in user.
- Agent Identity (GA) registers a personal agent tied to a Managed By user and inherits that user's permissions, Agent Access (GA) restricts scopes such as Case read/edit and Account read with no delete, and Agent Tracing (Beta) records a trace for each agent call.
- Path A needs the agent's token supplied through the environment, so each token expires, one token means one user per server, and the agent can call the REST API directly; Path B has Claude Code handle sign-in and token refresh.
- The author recommends Path B for production because Salesforce hosts, secures, and refreshes tokens, and removing a tool means editing the hosted server instead of redeploying code.

## Links
- **Get Started** [docs]: Salesforce Hosted MCP Servers give AI agents a secure, governed way to interact with Salesforce data and automation. Using the open  
  Mentioned as "Salesforce Hosted MCP Servers"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html
- **Introduction to REST API** [docs]: REST API provides you with programmatic access to your data in Salesforce. The flexibility and scalability of REST API make it an excellent choice for  
  Mentioned as "Salesforce REST API"  
  https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_rest.htm
- **field-level security** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.users_profiles_field_perms.htm&type=5
- **Agent Identity** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_give_an_agent_an_identity.htm&type=5
- **Agent Access** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_control_third_party_agent_access.htm&type=5
- **Agent Tracing (Beta)** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_tracing_agent_activity.htm&type=5
- **Authorization Code Flow with Proof Key for Code Exchange (PKCE) - Auth0 Docs** [other]: Learn how the Authorization Code flow with Proof Key for Code Exchange (PKCE) works and why you should use it for native and mobile apps.  
  Mentioned as "OAuth 2.0 authorization code flow with PKCE (Proof Key for Code Exchange)"  
  https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce
- **Introduction to REST API** [docs]: REST API provides you with programmatic access to your data in Salesforce. The flexibility and scalability of REST API make it an excellent choice for  
  Mentioned as "Salesforce REST API"  
  https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest.html
- **Apex Developer Guide** [docs]: Apex Developer Guide  
  Mentioned as "Apex invocable action"  
  https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-annotation-invocablemethod.html
- **Apex Actions** [docs]: Invoke Apex methods annotated with  
  Mentioned as "invocable actions endpoint"  
  https://developer.salesforce.com/docs/atlas.en-us.api_action.meta/api_action/actions_obj_apex.htm
- **Build Custom MCP Servers** [docs]: Salesforce ships various standard MCP servers bundling out-of-box capabilities oriented around discrete product areas. To combine MCP tools from diffe  
  Mentioned as "custom hosted MCP server"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/custom-servers.html
- **Reference** [docs]: Reference  
  Mentioned as "SObject Reads"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/references/reference/sobject-reads.html
- **Headless Toolkit App** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_headless_toolkit_app_home.htm&release=264&type=5
- **external client apps** [docs]: no description available  
  https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.external_client_apps.htm&type=5
- **Reference** [docs]: Reference  
  Mentioned as "more"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/references/reference/servers-reference.html
- **General Best Practices** [docs]: Follow these best practices as you deploy Model Context Protocol (MCP)-based integrations in your enterprise architecture.  
  Mentioned as "hosted MCP servers general best practices"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/general-best-practices.html
- **Salesforce Agent Integration Protocols** [other]: This documentation outlines the protocols governing third-party artificial intelligence ("Agents") accessing Salesforce APIs.  
  https://developer.salesforce.com/salesforce-agent-integration-protocols
- **Salesforce APIs License and Terms of Service** [other]: Legal terms and license requirements for accessing and using Salesforce (SFDC) APIs and services.  
  Mentioned as "Salesforce APIs terms of service"  
  https://www.salesforce.com/company/legal/sfdc-api-terms-of-service/
- **Bulk API 2.0** [docs]: Perform ingest and query operations with Salesforce Bulk API 2.0. The REST-based Bulk API 2.0 provides a programmatic option to asynchronously insert,  
  https://developer.salesforce.com/docs/platform/api-asynch/guide/bulk-api-2-0.html
- **draft-ietf-oauth-identity-assertion-authz-grant-06** [other]: Identity Assertion JWT Authorization Grant (Internet-Draft, 2026)  
  Mentioned as "Identity Assertion JWT Authorization Grant (ID-JAG) standard"  
  https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant
- **How Agents Will Work with Salesforce, and What It Will Cost - Salesforce** [other]: In March at TDX, we announced our plan for MCP access to Salesforce and in July we launched our Headless 360 MCP server in beta, available to everyone.  
  Mentioned as "how agents will be packaged and priced"  
  https://www.salesforce.com/news/stories/agents-pricing-packaging-update/
- **enabling the new Headless Toolkit App** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=platform.headless_toolkit_app_org_prep.htm&type=5
- **Agentforce** [docs]: Expose Agentforce agents and Prompt Builder templates as MCP tools to allow external AI assistants to invoke Salesforce's native AI capabilities as pa  
  Mentioned as "Expose Agentforce agents and prompt templates as tools"  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/agentforce.html
- **Security Best Practices** [docs]: Secure your deployment with proper authentication, permission controls, and monitoring.  
  https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/security-best-practices.html
- **Architecting with the Headless Toolkit** [other]: AIforce is the idea that Salesforce can be used anywhere, by humans or agents, without the browser UI. Headless Toolkit is the builder-facing layer th  
  https://architect.salesforce.com/docs/architect/fundamentals/guide/architecting-with-headless-toolkit
- **Connect Claude with Salesforce Hosted MCP Servers** [other]: Stop logging into Lightning Experience for daily operations. Learn how to securely configure external tools like Claude Code to interact directly with the Salesforce Platform using standard and custom Hosted MCP Servers.  
  https://developer.salesforce.com/blogs/2026/05/connect-claude-with-salesforce-hosted-mcp-servers
- **How to Secure Salesforce Hosted MCP Servers** [other]: Learn how to secure Salesforce Hosted MCP Servers from authentication, authorization, permission controls, and logging.  
  https://developer.salesforce.com/blogs/2026/06/how-to-secure-salesforce-hosted-mcp-servers
- **Demo code for this post** [repo]: no description available  
  https://github.com/albarivas/mcp-servers-vs-apis-demo
- **GitHub - forcedotcom/mcp-hosted: Salesforce Hosted MCP Servers · GitHub** [repo]: Salesforce Hosted MCP Servers. Contribute to forcedotcom/mcp-hosted development by creating an account on GitHub.  
  Mentioned as "forcedotcom/mcp-hosted"  
  https://github.com/forcedotcom/mcp-hosted
- **albarivas (Alba Rivas) · GitHub** [repo]: Principal Developer Advocate at Salesforce. Former Salesforce MVP and dreamOlé organiser. 12x Certified. @AlbaSFDC. linkedin.com/in/alba-rivas - albarivas  
  Mentioned as "GitHub"  
  https://github.com/albarivas

## Suggested tasks
- [ ] In a scratch org, register a personal agent identity with PKCE and restrict it with Agent Access (Case read/edit, Account read, no delete), then confirm a Case delete is blocked (M)
- [ ] Build a small hosted MCP server exposing an Apex invocable action with a business-rule guard, and compare its tool-removal workflow against a local REST-based MCP server (L)
- [ ] Audit existing integrations and agent connections in our repo for shared integration users and move interactive agent access to per-user OAuth (M)
