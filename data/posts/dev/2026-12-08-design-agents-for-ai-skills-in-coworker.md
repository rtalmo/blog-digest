---
title: "Design Agents for AI Skills in Coworker"
url: https://developer.salesforce.com/blogs/2026/12/design-agents-for-ai-skills-in-coworker
source: dev
date: 2026-12-08
authors: ["Mohith Shrivastava"]
topics: ["Agentforce & AI", "Apex & Code"]
---

- AI Skills in Coworker are GA but cannot directly call Apex or Flow—developers build Agentforce agents that skills orchestrate by intent matching based on precise agent and skill descriptions.
- Two deployment models: publish a skill with agents for org-wide consistency, or distribute it as a template for users to copy and customize while reusing the same agent logic.
- Best practices include: one precise job per agent, lead answers with key facts (Coworker consolidates them), set `require_user_confirmation: True` on data changes, keep actions under 90-second timeout, and grant access via permission sets.
- Build agents with Agent Script pointing to existing Apex and Flow; example orchestrates Renewal_Desk (Apex scoring + Data 360) and Escalation_Desk (Apex queries + Flow assignment) in one skill.

## Links
- **Introducing AI Skills in Coworker: Turn Your Best Practices Into Reusable Workflows - Salesforce** [other]: AI Skills in Coworker are generally available. Describe a repeatable task once in plain language, and Coworker runs it consistently every time.  
  Mentioned as "AI Skills in Agentforce Coworker"  
  https://www.salesforce.com/blog/ai-skills-in-coworker/
- **Agentforce Coworker** [docs]: Powered by Data 360, Agentforce Coworker is your AI-powered agent, connecting all your work tools into one conversational interface. Instead of juggli  
  https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-home.html
- **Skill Builder** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_intro.htm&type=5
- **govern all skills in the org** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_give_users_access.htm&type=5
- **data library** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.data_library_concept.htm&type=5
- **What Are Employee Agents?** [other]: Discover how employee-facing AI agents automate tasks and boost productivity. Learn how these internal tools transform HR, IT, and daily workflows.  
  Mentioned as "employee agents"  
  https://www.salesforce.com/agentforce/agentforce-for-employees/employee-agents/
- **Intro to Agent Script Language Fundamentals** [other]: Learn how to master Agent Script to build agents using hybrid reasoning: the perfect balance of deterministic logic and generative power.  
  https://developer.salesforce.com/blogs/2026/02/agent-script-decoded-intro-to-agent-script-language-fundamentals
- **How to Debug Agent Script** [other]: Learn how to debug Agent Script in Agentforce Builder, DX extension, and with Agentforce Vibes. Trace routing, variables, and reasoning loops to fix issues fast.  
  https://developer.salesforce.com/blogs/2026/03/agent-script-decoded-how-to-debug-agent-script
- **Salesforce CLI** [other]: Salesforce CLI is a command-line interface for Salesforce DX features.  
  https://developer.salesforce.com/tools/salesforcecli
- **Master the Agentic Development Lifecycle for Agentforce** [other]: Learn how to design, build, test, and deploy Agentforce agents using plain language, Agent Skills, and a design-first development lifecycle.  
  https://developer.salesforce.com/blogs/2026/06/master-the-agentic-development-lifecycle-for-agentforce
- **Search Agent and Agent Delegation in Agentforce Coworker** [docs]: When you turn on Agentforce Coworker, Salesforce creates a platform-managed Search Agent that you can't modify. To expand its capabilities, Agentforce  
  Mentioned as "where to hand off a request"  
  https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-customize-delegate-agent.html
- **create the skill in Agentforce Studio** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_create_studio.htm&type=5
- **Share the skill** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_manage.htm&type=5
- **distribute the skill** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_distribute.htm&type=5
- **Only one version runs at a time** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_versions.htm&type=5
- **create a skill from Coworker** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_create_coworker.htm&type=5
- **copy is an editable skill they own** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.skill_builder_copy.htm&type=5
- **Sign in to Trailblazers** [other]: Find and sign in to your Slack workspace.  
  Mentioned as "Trailblazer Community on Slack"  
  https://trailblazers.enterprise.slack.com/
- **GitHub - msrivastav13/coworker-multi-agent-skills: Example: an AI Skill in Agentforce Coworker orchestrating two Agentforce agents backed by Apex and Flow · GitHub** [repo]: Example: an AI Skill in Agentforce Coworker orchestrating two Agentforce agents backed by Apex and Flow - msrivastav13/coworker-multi-agent-skills  
  Mentioned as "Example code on GitHub"  
  https://github.com/msrivastav13/coworker-multi-agent-skills
- **Agentforce DX** [docs]: Salesforce Developer Website  
  Mentioned as "Build Agents with Agentforce DX"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx.html
- **msrivastav13 (Mohith Shrivastava) · GitHub** [repo]: Principal Developer Advocate @salesforce. msrivastav13 has 99 repositories available. Follow their code on GitHub.  
  Mentioned as "GitHub"  
  https://github.com/msrivastav13

## Suggested tasks
- [ ] Build the two-agent example in a scratch org (Renewal_Desk and Escalation_Desk) and test skill orchestration in Coworker end-to-end (M)
- [ ] Audit your existing Apex and Flow for agent suitability and load-test against the 90-second timeout threshold (M)
- [ ] Set up agent permission sets (XML metadata) and verify agents are callable in Coworker (S)
