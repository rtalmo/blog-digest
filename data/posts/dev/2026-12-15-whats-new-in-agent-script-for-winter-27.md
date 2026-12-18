---
title: "What\u2019s New in Agent Script for Winter \u201927"
url: https://developer.salesforce.com/blogs/2026/12/whats-new-in-agent-script-for-winter-27
source: dev
date: 2026-12-15
authors: ["Mohith Shrivastava"]
topics: ["Agentforce & AI", "Releases"]
---

- Winter '27 adds safety classification overrides: a subagent named exactly like a built-in classifier (Reverse_Engineering, Prompt_Injection, Inappropriate_Content) supplies its description as the classification rule, and its instructions and actions never run.
- Retriever actions (Beta) can target a retriever directly with retriever:// and no prompt template, with two patterns: the LLM chooses when to search (Option A) or results are fetched every turn in before_reasoning (Option B).
- Channel-specific output is controlled with render rules per connection, the reserved json format for raw output, show_and_return, and branching on @system_variables.current_connection.
- Adaptive language mode is GA (adaptive: True in the language block), but it is ignored on voice channels and needs an explicit rule for mid-conversation language switches.
- Model selection now covers the agent, subagents, and a new processors.model_config block for background processes, and GPT-4.1 should be moved off before OpenAI retires it around March 2027. Validate only checks structure, so a bad model name or invalid params (such as max_tokens: 1) can break every preview turn, and the post advises a live preview and compiled-agent inspection before shipping.

## Links
- **tune safety classifications** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_safety_classifications_tuning.htm&release=264&type=5
- **ground answers with retriever actions** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_einstein_retriever_actions.htm&release=264&type=5
- **Adaptive language mode is now generally available (GA)** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_adaptive_language_ga.htm&release=264&type=5
- **moving its reasoning engine from GPT-4.1 to GPT-5.6 Luna** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_einstein_models_agentforce_builder_model_change.htm&release=264&type=5
- **Agentforce Safety Protections** [docs]: Agentforce checks every user message for unsafe requests before your agent runs. If there's a match against one of the built-in safety classifications  
  Mentioned as "safety classifications guide"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-safety-protections.html
- **Ground Your Agent with Data Libraries** [docs]: Agentforce Data Libraries (ADL) connect your Agentforce agents to trusted data sources, which improves the accuracy of their responses. Data libraries  
  Mentioned as "Agentforce Data Library"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx-adl.html
- **Express Libraries** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=ai.data_library_express_learn_about.htm&type=5
- **agent adl create** [docs]: Create an Agentforce Data Library.  
  https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_agent_adl_create.html
- **agent adl upload** [docs]: Upload a file to an SFDRIVE Agentforce Data Library.  
  https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_agent_adl_upload.html
- **After Reasoning** [docs]: Agentforce runs a subagent's  
  Mentioned as "before_reasoning"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-before-after-reasoning.html
- **Variables** [docs]: Variables store information about the agent's current state across subagents and turns.  
  Mentioned as "slot filling"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-patterns-variables.html
- **Variables (System)** [docs]: Agent Script provides predefined, prepopulated system variables that you can use in your agent. To access system variables, use  
  Mentioned as "user_input"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-variables-system.html
- **Connection instructions** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_einstein_agentforce_connection_instructions.htm&release=264&type=5
- **Agent Script Blocks** [docs]: A script consists of blocks where each block contains a set of properties. These properties can describe data or procedures. Agent Script contains sev  
  Mentioned as "connection block"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-blocks.html
- **Render Rules** [docs]: Use a render rule to specify different action output formats for different channels. For example, you can tell Agentforce to render the action's outpu  
  Mentioned as "Render rules"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-render-rules.html
- **Response Formats by Connection** [docs]: Use render rules to tailor an action's output for a specific connection, so your agent shows the right UI on every channel.  
  Mentioned as "isn’t filtered"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-patterns-render-rules.html
- **with keyword** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_render_ecv2.htm&release=264&type=5
- **Configure Reasoning Models** [docs]: By default, Agentforce uses the  
  Mentioned as "set a model per subagent"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-model.html
- **Configure Background Process Models** [docs]: Agentforce runs background processes before and after a subagent's reasoning loop. For example, one process checks that the response is grounded in it  
  Mentioned as "background processes"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-processor-models.html
- **processors block** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=release-notes.rn_agentforce_processor_models.htm&release=264&type=5
- **How to Debug Agent Script** [other]: Learn how to debug Agent Script in Agentforce Builder, DX extension, and with Agentforce Vibes. Trace routing, variables, and reasoning loops to fix issues fast.  
  https://developer.salesforce.com/blogs/2026/03/agent-script-decoded-how-to-debug-agent-script
- **GitHub - forcedotcom/agents · GitHub** [repo]: Contribute to forcedotcom/agents development by creating an account on GitHub.  
  Mentioned as "@salesforce/agents"  
  https://github.com/forcedotcom/agents
- **agent-script-winter27/scripts/lab/compile-agent.cjs at main · msrivastav13/agent-script-winter27 · GitHub** [repo]: Sample agents, test scripts, and evidence for the Salesforce Developers blog post: What's New in Agent Script for Winter '27 - agent-script-winter27/scripts/lab/compile-agent.cjs at main · msrivastav13/agent-script-winter27  
  Mentioned as "compile-agent.cjs"  
  https://github.com/msrivastav13/agent-script-winter27/blob/main/scripts/lab/compile-agent.cjs
- **GitHub - msrivastav13/agent-script-winter27: Sample agents, test scripts, and evidence for the Salesforce Developers blog post: What's New in Agent Script for Winter '27 · GitHub** [repo]: Sample agents, test scripts, and evidence for the Salesforce Developers blog post: What's New in Agent Script for Winter '27 - msrivastav13/agent-script-winter27  
  Mentioned as "GitHub"  
  https://github.com/msrivastav13/agent-script-winter27
- **Sign in to Trailblazers** [other]: Find and sign in to your Slack workspace.  
  Mentioned as "Trailblazer Community on Slack"  
  https://trailblazers.enterprise.slack.com/
- **Reference** [docs]: Use this reference to look up Agent Script syntax, keywords, and concepts. For common patterns and examples, see  
  Mentioned as "Agent Script Reference"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-reference.html
- **Agentforce DX** [docs]: Salesforce Developer Website  
  Mentioned as "Build Agents with Agentforce DX"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx.html
- **msrivastav13 (Mohith Shrivastava) · GitHub** [repo]: Principal Developer Advocate @salesforce. msrivastav13 has 99 repositories available. Follow their code on GitHub.  
  Mentioned as "GitHub"  
  https://github.com/msrivastav13

## Suggested tasks
- [ ] Add a Reverse_Engineering classification override with a 'Does NOT apply to' list to a sandbox agent, then run a live preview with a set of benign and adversarial prompts to measure false positives (M)
- [ ] Convert one subagent to a retriever action (Option B, before_reasoning) against a Data Library in a scratch org, then confirm the target name by reading the GenAiFunction invocationTarget (M)
- [ ] Add model_config with GPT-5.6 Luna to a test agent, run the same conversation set on both models, and check the compiled JSON for each node's modelConfiguration (S)
