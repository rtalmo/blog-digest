---
title: "Code Extensions: Call Generative Models from Scripts and Functions"
url: https://developer.salesforce.com/blogs/2026/12/code-extensions-call-generative-models-from-scripts-and-functions
source: dev
date: 2026-12-03
authors: ["Deepti Rajagopal"]
topics: ["Data Cloud", "Agentforce & AI"]
---

- Code extension in Data 360 lets Python scripts and functions call generative models configured in the org through generative model callouts, routed via the Salesforce LLM gateway.
- The script example cleans support-case text by stripping HTML, masking emails and phone numbers, capping length at 2000 characters, dropping rows under 30 characters, and deduplicating before calling the model once per unique text.
- The llm_gateway_generate_text_col helper returns a struct with status, response, error_code, and error_message per row, so the job continues past per-row failures and status columns can flag rows that need a retry.
- The function example uses a model call inside a search index chunking function to split contracts at clause boundaries marked with ---CHUNK---, rather than by fixed size, so retrieved chunks are less likely to cut a clause in half.
- The post notes that every row or document sent is a model call, so it recommends a small sample first and points to repartition() and compute types for throughput, with batched calls and better scaling still on the roadmap.

## Links
- **Code extension** [docs]: no description available  
  https://help.salesforce.com/s/articleView?id=data.c360_a_code_extension.htm&type=5
- **Model API Names** [docs]: To access an LLM with the Models API, you must know its API name.  
  Mentioned as "configured in your Salesforce org"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/models-api-names.html
- **Call Generative AI Models in Batch Transform Scripts** [docs]: Call generative AI models from your code extension batch transform scripts to enrich your data. Send prompts and data from a data lake object (DLO) or  
  Mentioned as "generative model callouts in scripts"  
  https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/use-llm-gateway-in-custom-script.html
- **Use LLM Gateway Calls in Custom Chunking Functions** [docs]: Make LLM gateway calls from custom chunking functions when your chunking behavior depends on semantic understanding. Use this approach to define chunk  
  Mentioned as "functions"  
  https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/use-llm-gateway-in-custom-function.html
- **Supported Models** [docs]: Understand supported large language models (LLMs) from multiple providers for embedded features, such as Prompt Builder, and Models API. Identify the  
  Mentioned as "for the models you can use"  
  https://developer.salesforce.com/docs/ai/agentforce/guide/supported-models.html
- **GitHub - forcedotcom/datacloud-customcode-python-sdk · GitHub** [repo]: Contribute to forcedotcom/datacloud-customcode-python-sdk development by creating an account on GitHub.  
  Mentioned as "forcedotcom/datacloud-customcode-python-sdk"  
  https://github.com/forcedotcom/datacloud-customcode-python-sdk
- **Client Challenge** [other]: no description available  
  Mentioned as "PyPI"  
  https://pypi.org/project/salesforce-data-customcode/
- **GitHub - salesforcecli/plugin-data-code-extension · GitHub** [repo]: Contribute to salesforcecli/plugin-data-code-extension development by creating an account on GitHub.  
  Mentioned as "salesforcecli/plugin-data-code-extension"  
  https://github.com/salesforcecli/plugin-data-code-extension
- **Code Extension in Data 360** [docs]: :::note As of October 14, 2025, Data Cloud has been rebranded to Data 360. During this transition, you may see references to Data Cloud in our applica  
  Mentioned as "Data 360 Code Extension"  
  https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/use-custom-code.html
- **Extend Data 360 with Code Extension** [other]: no description available  
  https://www.youtube.com/playlist?list=PLACV3VmGs318
- **Run Complex Data Transformations in Data 360 with Code Extension** [other]: Build, deploy, run, and troubleshoot complex transformations with Python and PySpark while keeping execution governed by Data 360.  
  https://developer.salesforce.com/blogs/2026/09/build-deploy-run-and-troubleshoot-complex-transformations-with-python-and-pyspark-while-keeping-execution-governed-by-data-360
- **Pro-Code Chunking of Data 360 Search Indexes for Agentforce** [other]: Learn how pro-code chunking with Data 360 Code Extension functions gives Agentforce the right context by preserving complex tables and conversations, masking PII, and improving search indexes.  
  https://developer.salesforce.com/blogs/2026/09/pro-code-chunking-of-data-360-search-indexes-for-agentforce

## Suggested tasks
- [ ] Run the support-case script against a small sample DLO in a Data 360 sandbox, and check the llm_status__c and llm_error__c columns for failed rows (M)
- [ ] Add a pre-filter step to an existing text-enrichment job in your own data pipeline that strips markup and masks PII before any model call, then compare call counts (S)
- [ ] Prototype a clause-aware chunking function on a few sample contracts and compare search results against default size-based chunking (L)
