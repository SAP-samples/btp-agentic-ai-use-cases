# Custom Industry AI Agents with SAP BTP and SAP Business AI
[![License: Apache2](https://img.shields.io/badge/License-Apache2-green.svg)](https://opensource.org/licenses/Apache-2.0)
[![REUSE status](https://api.reuse.software/badge/github.com/SAP-samples/btp-agentic-ai-use-cases)](https://api.reuse.software/info/github.com/SAP-samples/btp-agentic-ai-use-cases)

<!-- Custom Industry AI Agents samples leveraging Joule Studio(LCNC), Joule Studio Code Editor(Low-Code) and SAP Cloud SDK for AI  -->

# ATTETION
> 1. All `package.json` and `package-lock.json` files in this repository have been renamed to `package.txt` and `package-lock.txt`. After cloning the content, please rename them back to their original names and run an `npm audit fix --force` after `npm install`.
> 2. All `requirements.txt` files in this repository have been renamed to `requirements.bak`. After cloning the content, please rename them back to their original name.

## Descriptions
<!-- Please include SEO-friendly description -->
This GitHub repository contains a collection of Custom Industry AI Agent samples presented during the webinar series [Reimagine your customer’s business processes with AI Agents](https://partneredge.sap.com/en/library/education/products/btp/build/e_ep_use-cases_ai-foundation.html?#accordion-panel-section-libraryItem-descriptionSection-accordionitem_694022). 
Each numbered folder in the repository corresponds to the code presented in an individual session. 
Every folder represents a complete, runnable project focused on a specific use case with SAP BTP.
To develop a particular project, please follow the instructions provided in the README.md file within that folder. <br/>

Use Case | Description | SAP BTP Services | Blog Post
---------|----------|----------|----------
[`10-Escalation Assistant with Joule Studio`](10-escalation-assistant-joule-studio) | The webinar [Increase business outcomes by unleashing the power of AI agents](https://partneredge.sap.com/en/library/education/psd/2025/jun/e_oe_te_w_PSD_WEB_00010558.html) takes an in-depth look at custom AI agents within the SAP ecosystem and explores how SAP partners can build industry-specific content-based AI agents using Joule Studio no-code/low-code approach. On this session you will gain an understanding of AI agents and how they can help transform and optimize business processes. The associated prototype use case features a custom AI agent (Escalation Assistant) designed to support a Support Manager by streamlining the escalation-to-resolution process. | Joule Studio Agent Builder | [blog post](https://community.sap.com/t5/technology-blog-posts-by-sap/increase-business-outcomes-by-unleashing-the-power-of-ai-agents/ba-p/14334771)
[`20-Joule Integration with Code-based Agent`](20-joule-a2a-code-based-agent) | Joule integration with code-based agent(deep research agent) through<br/> - **A2A(Agent-to-Agent)**: [deep_research_a2a](./20-joule-a2a-code-based-agent/deep_research_a2a/) with timeout <= 1 mins<br/> - **Async API**: [deep_research_api](./20-joule-a2a-code-based-agent/deep_research_api/) with timeout <= 5 mins <br/> - **A2A Client Service**: [a2a_client_service](./20-joule-a2a-code-based-agent/a2a_client_service/) with Streaming | Joule Studio Agent Builder, Joule Studio Code Editor | Work-in-Progress

## Known Issues

No known issues.

## How to obtain support

[Create an issue](https://github.com/SAP-samples/<repository-name>/issues) in this repository if you find a bug or have questions about the content.

For additional support, [ask a question in SAP Community](https://answers.sap.com/questions/ask.html).

## Contributing

If you wish to contribute code, offer fixes or improvements, please send a pull request. Due to legal reasons, contributors will be asked to accept a DCO when they create the first pull request to this project. This happens in an automated fashion during the submission process. SAP uses [the standard DCO text of the Linux Foundation](https://developercertificate.org/).

## License

Copyright (c) 2026 SAP SE or an SAP affiliate company. All rights reserved. This project is licensed under the Apache Software License, version 2.0 except as noted otherwise in the [LICENSE](LICENSE) file.
