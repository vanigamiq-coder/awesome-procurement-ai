# Awesome Procurement AI

Curated list of **open-source** procurement, RFQ, supplier-management and sourcing-automation projects. Each entry is a real, public repository with a one-line description. No paid tools, no vendor pitches.

> Maintained by [InnoSynth](https://innosynth.org) (a DPIIT-recognized AI startup, Tiruppur, India). We build [VanigamIQ](https://vanigamiq.com) (AI agents for ERP procurement). This list is for engineers comparing options — contributions and additions welcome via PR.
>
> ## ERP & open ERP with a procurement module
>
> - [frappe/erpnext](https://github.com/frappe/erpnext) — Open-source ERP (Python/JS) with a full buying module: RFQs, purchase orders, supplier scorecards, and a purchase workflow that can be extended with AI.
> - - [invento-software-limited/epcforge](https://github.com/invento-software-limited/epcforge) — EPCForge app for ERPNext v16: construction BOQs to project tasks and material re-ordering.
>  
>   - ## RFQ / sourcing automation
>  
> - [Supplier Quote Diff](https://github.com/huanghe0932-rgb/superstorm-skills/tree/main/skills/supplier-quote-diff) — Compare two revisions of a supplier CSV by SKU and flag changed units or currencies before calculating price differences.
> - - [mbs20/procureflow](https://github.com/mbs20/procureflow) — Open-source RFQ comparison and deterministic procurement decision engine with evidence-backed documentation.
>   - - [mrazprojects/procureflow](https://github.com/mrazprojects/procureflow) — AI-assisted RFQ evaluation and supplier comparison system (Python/Streamlit).
>     - - [started12/AI-Procurement-Automation](https://github.com/started12/AI-Procurement-Automation) — End-to-end AI procurement automation on n8n (RFQ generation, supplier comparison).
>       - - [B2bBridge/b2b-procurement-portal](https://github.com/B2bBridge/b2b-procurement-portal) — Serverless digital procurement portal: RFQ automation, bid comparison, supplier management.
>         - - [aws-samples/sample-multi-agent-procure-to-pay](https://github.com/aws-samples/sample-multi-agent-procure-to-pay) — Multi-agent procure-to-pay reference (8 autonomous agents) on AWS Bedrock AgentCore.
>           - - [rakesh-itnal/Multi-agent-RAG-Procurement-Audit](https://github.com/rakesh-itnal/Multi-agent-RAG-Procurement-Audit) — RAG-powered multi-agent AI for procurement document analysis and audit.
>             - - [yassinshebl/qamh-service-desk](https://github.com/yassinshebl/qamh-service-desk) — Internal procurement service desk for Qamh Foods built twice (n8n no-code vs a Python + LangChain agent with 3 typed tools and per-conversation memory) to compare the two approaches directly.
>               - - [raizo07/kobara-agent](https://github.com/raizo07/kobara-agent) — Audit-first procurement agent for small market vendors on Celo: capped session wallet, a proof-of-human wholesale gate, and onchain delivery confirmation.
>                 - - [amossyc/RFQ_App](https://github.com/amossyc/RFQ_App) — End-to-end RFQ workflow automation for a customer procurement portal (Outlook → export → fill from a pricelist → import → reply), with the human always reviewing and submitting.
>                   - - [moatazsaad/ai-operations-automation-agent](https://github.com/moatazsaad/ai-operations-automation-agent) — Plain-English procurement questions answered from SQL, never the model (deterministic-numbers procurement Q&A).
>                     - - [MjeedMalki/rfq-to-crm-automation](https://github.com/MjeedMalki/rfq-to-crm-automation) — n8n + LLM + OCR workflow that turns RFQ emails (including scanned attachments) into validated, deduplicated Zoho CRM records.
>                       - - [xxxGalaxy/InquiryDesk](https://github.com/xxxGalaxy/InquiryDesk) — Local RFQ automation for foreign-trade sales teams: parses inquiry emails, recalculates base price by a valid price list on quantity changes, drafts English replies; amounts computed by code, every outbound reply human-reviewed.
>                         - - [Rahul2899/po-exception-agent](https://github.com/Rahul2899/po-exception-agent) — Plumbline: purchase-order exception agent that matches supplier email/PDF confirmations to the PO in the ERP, books verifiable confirmations and drafts supplier queries on missing detail.
>                           - - [rupeshpanda/enterprise-a2a-po-status-lab](https://github.com/rupeshpanda/enterprise-a2a-po-status-lab) — Buyer and supplier AI agents exchange live purchase-order status over the Agent2Agent (A2A) protocol without either side exposing its ERP.
>                             - - [sumeet2007-code/sourcebridge](https://github.com/sumeet2007-code/sourcebridge) — AI-powered Indian B2B product-sourcing platform connecting Indian manufacturers to global buyers; server-side AI matching with a deterministic fallback that never fabricates certifications or prices.
>                               - - [Mr-Bathwal/procureflow](https://github.com/Mr-Bathwal/procureflow) — AI agent that runs procure-to-pay inside ERPNext and reads back every written record for verification.
>                                 - - [Zion-support/ai-procurement-copilot](https://github.com/Zion-support/ai-procurement-copilot) — AI Procurement Copilot for supplier comparison, RFQ drafting and spend analysis.
>                                   - - [Mukul202/rfq-quote-triage](https://github.com/Mukul202/rfq-quote-triage) — Supplier-quote triage for a procurement desk: normalised comparison of incoming quotes.
>                                     - - [yigitcan-ozturk/rfqdiff](https://github.com/yigitcan-ozturk/rfqdiff) — Transparent supplier-quotation comparison for structured procurement documents.
>                                       - - [mayur19/bidflow](https://github.com/mayur19/bidflow) — Procurement & supplier bidding: purchase requests, budgets, RFQs and supplier comparison.
>                                        
>                                         - ## Agent frameworks that power procurement automation
>                                        
>                                       - - [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — Role-based multi-agent orchestration framework.
>                                         - - [microsoft/autogen](https://github.com/microsoft/autogen) — Agentic AI framework from Microsoft (now archived; successor is the Microsoft Agent Framework).
>                                           - - [google/adk-python](https://github.com/google/adk-python) — Google Agent Development Kit (code-first agent toolkit).
>                                             - - [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — Build resilient, stateful agents.
>                                               - - [langhost/langhost](https://github.com/langhost/langhost) — Open-source, self-hosted LangGraph Agent Server (Postgres + Redis).
>                                                
>                                                 - ## Self-hosted / offline agent runtime
>                                                
>                                               - - [vllm-project/vllm](https://github.com/vllm-project/vllm) — High-throughput local LLM inference/serving engine.
>                                                 - - [kortix-ai/CompanyOS](https://github.com/kortix-ai/CompanyOS) — Open-source OS for the AI-native company.
>                                                   - - [windmill-labs/windmill](https://github.com/windmill-labs/windmill) — Code-first self-hosted platform for workflows, apps and AI agents.
>                                                    
>                                                     - ---
>
> ### Contributing
>
> Open a PR to add a **public, non-commercial or open-source** project that genuinely fits procurement/RFQ/sourcing automation. One line, a real repo link, no vendor marketing. We keep the list honest and deduplicated.
> 
