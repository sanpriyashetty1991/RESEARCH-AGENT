# Research Agent

An agentic AI research companion built with **Langflow** and **IBM watsonx.ai (IBM Granite models)** to synthesize scattered academic sources, process multimodal inputs, detect citation gaps, and produce structured research insights.

## The Challenge
Researchers, students, and professionals deal with scattered papers, preprints, notes, and experimental data across multiple platforms. Filtering relevant knowledge, summarizing insights, and tracking emerging directions in real time is slow and error-prone.

## Features & Objectives
- **Fuse Academic Sources:** Synthesizes papers, journals, preprints, and repositories into concise literature reviews while distinguishing source types.
- **Multimodal Research Input:** Accepts queries, notes, chart/table values, and PDFs, turning them into structured summaries and references.
- **Predictive & Agentic Layer:** Highlights emerging trends, detects citation gaps, and predicts promising future research directions.
- **Visualize Research Insights:** Generates blueprints and schemas for topic clusters, citation maps, trend/sentiment views, and knowledge graphs.

## Tech Stack
- **LLM:** IBM Granite Instruct Model (via IBM watsonx.ai)
- **Agent Framework:** Langflow (`Chat Input -> Agent -> Chat Output`)
- **APIs & Auth:** IBM Cloud IAM API Key & watsonx.ai Runtime API Endpoint
- **Memory:** Session-based conversation history (extensible with Vector Store / RAG for PDFs)
- **Platform:** Langflow Playground + IBM watsonx.ai Studio (Lite Plan)

## How to Run
1. Provision **watsonx.ai Studio** and **watsonx.ai Runtime** on IBM Cloud (Lite plan).
2. Create a project in watsonx.ai Studio, associate the Runtime service, and copy your **Project ID**.
3. Generate an **IBM Cloud API Key** under **Manage -> Access (IAM) -> API keys**.
4. Open **Langflow**, create a **Blank Flow** (or import the exported JSON flow), and add:
   - `Chat Input`
   - `Agent` (Provider: **IBM watsonx.ai**)
   - `Chat Output`
5. Configure the `Agent` node with your **API Key**, **API Endpoint**, **Project ID**, and **IBM Granite** model name.
6. Paste the 9-section **Agent Instructions** prompt into the Agent node.
7. Wire `Chat Input -> Agent.Input` and `Agent.Response -> Chat Output`, click **Run**, and test in the **Playground**.

## Prompt Design
Uses a 9-section behavioral prompt covering:
1. Scholarly, scoped conversational intake (1–2 questions per turn)
2. Step-by-step data collection & validation
3. Cross-source synthesis, citation-gap detection & trend forecasting
4. Structured output template & visualization blueprints
5. Integrity & anti-fabrication guardrails (no invented DOIs or metrics)
6. Role- and domain-aware personalization
7. Dynamic adaptability on new papers/critiques
8. Transparent error handling for missing metadata or retrieval limits
9. Actionable follow-up support (screening matrices, BibTeX checklists)

## Integrity & Disclaimer
AI-synthesized literature insights require human verification against primary sources before publication, grant submission, or policy/clinical use.

## Future Enhancements
- Live integrations with arXiv, Semantic Scholar, PubMed, and Crossref APIs
- Vector store / multimodal RAG for PDF chunking and chart extraction
- Interactive Streamlit/Plotly dashboard for topic clusters, citation maps, and knowledge graphs
- Automated DOI verification and citation-grounding checks
