---
title: "Bring Salesforce Developer Docs into Your AI Tools"
url: https://developer.salesforce.com/blogs/2026/11/bring-salesforce-developer-docs-into-your-ai-tools
source: dev
date: 2026-11-24
authors: ["Kyle Jackson"]
topics: ["DevOps & Tooling", "Agentforce & AI"]
---

- Newer Salesforce Developers docs pages now have an action row under the title with Copy as Markdown, View as Markdown, and View llms.txt always visible, plus a More actions (⋯) menu split into This Page and All Documentation.
- Markdown actions arrived in June 2026 (copy page, view Markdown, copy Markdown URL); in October 2026 the toolbar added View/Copy URL to llms.txt and Open in ChatGPT, Claude, or Perplexity.
- The main llms.txt indexes 40+ products, and each product has its own llms.txt linking to the Markdown version of every page, so agents can find pages without web search.
- The Open in options pass links rather than page text (with a prefilled prompt naming the page and the docs llms.txt), so the assistant needs web access enabled.
- Caveats: actions appear only on English pages in the newer docs, not on translated pages or spec-generated API reference pages.

## Links
- **The /llms.txt file, v2.1 – llms-txt** [other]: A proposal to standardise on using an /llms.txt file to provide information to help agents use a website.  
  Mentioned as "open standard"  
  https://llmstxt.org/
- **main llms.txt file** [docs]: no description available  
  https://developer.salesforce.com/docs/llms.txt
- **llms.txt** [docs]: no description available  
  https://developer.salesforce.com/docs/llms-commerce-cloud.txt

## Suggested tasks
- [ ] Try Copy as Markdown on an LWC guide page and paste it into your IDE agent (e.g. Agentforce Vibes) to compare answer quality with a pasted URL (S)
- [ ] Add the Salesforce docs llms.txt URL and relevant product llms.txt links to your project's AI rules/agent instructions file (S)
- [ ] Test an agent workflow that uses llms.txt to locate and fetch Markdown doc pages without web search, and note which pages lack Markdown (e.g. API reference) (M)
