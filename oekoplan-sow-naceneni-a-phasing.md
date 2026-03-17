# Statement of Work
# AI Pricing Assistant for ePrukaz.cz

## Business Description

Oekoplan's sales and customer service teams are currently facing a capacity bottleneck. Customers frequently send email inquiries requesting price estimates for energy certificates (PENB), which requires Oekoplan staff to manually evaluate the request, navigate a highly complex pricing matrix, and draft a response.

This project aims to automate the heavy lifting of this process using Generative AI. The proposed solution will deploy an intelligent AI agent that reads incoming customer emails, understands specific customer requirements, automatically queries the existing ePrukaz pricing API, and prepares a draft response directly in Oekoplan's Microsoft 365 system. This allows the customer's team to simply review and send, drastically reducing response times, improving the end-customer experience, and freeing up the sales team to focus on closing deals rather than manual calculations.

## Simple ROI Calculation

The immediate return on investment can be estimated through time savings and infrastructure efficiency:

- **Time Saved:** Assuming ~20 pricing emails per week, with an average manual processing and drafting time of 10 minutes per email, the proposed solution will save approximately 3 to 4 hours of Oekoplan's sales capacity every week (roughly 15 hours a month).
    
- **Increased Conversion:** Customers receiving near-instant, accurate pricing are significantly more likely to convert than those waiting hours or days for a manual reply.
    
- **Operational Cost:** By utilizing a serverless, pay-as-you-go cloud architecture, costs are incurred only when an email is processed. The monthly running costs for the cloud infrastructure and AI model API calls will be negligible (estimated in the low single-digit dollars per month), resulting in an immediate and highly positive ROI for Oekoplan.    

## Brief Technical Description

The proposed solution will be built on Google Cloud Platform (GCP) utilizing a modern, serverless microservice architecture. This ensures zero maintenance overhead, high security, and a pay-as-you-go pricing model that scales perfectly with Oekoplan's business needs.

The core of the application will be a lightweight microservice hosted on **Google Cloud Run**. This service will act as the orchestrator. When a new email arrives, Microsoft 365 will notify the system. To ensure reliability and decouple the email ingestion from the processing logic, **Pub/Sub** will be utilized to queue incoming messages. The Cloud Run service will then pass the email content to **Vertex AI (Gemini Pro)**.

To solve the current prototype's struggle with the complex pricing logic, the proposed solution will implement advanced "Function Calling" (Tools) and a multi-step reasoning prompt. The AI will first map the customer's natural language to Oekoplan's specific YAML configuration parameters, identify any missing information, and then programmatically call the existing pricing API. The result is then formatted into a human-readable draft. All interactions and application states will be logged in **Firestore** (a serverless NoSQL database) for easy debugging and future analytics, while **BigQuery** can be optionally attached later for long-term business intelligence.

## Definitions of Success


- At least 90% of AI-generated drafts must require no more than minor text edits (e.g., greetings) to the calculated price before sending.
    
- A target reduction of 70% in manual data entry time for the sales team regarding standard pricing inquiries.
    
- The Oekoplan sales team reports a measurable reduction in time spent answering routine pricing emails.
    
- The end-to-end process—from receiving an email to the appearance of a draft in M365—shall average under 120 seconds.
    
- The cloud-hosted middleware shall maintain 99.5% availability during Oekoplan business hours.
    

****    

## Delivery Phases

### Phase 1: Proof of Concept (PoC)

The immediate goal is to fix the shortcomings of the current Python prototype by focusing purely on the AI's reasoning capabilities. The proposed solution will design a robust system prompt and intermediate mapping logic so the Gemini model fully understands Oekoplan's YAML configuration and the complexities of the pricing API.

To facilitate testing and validation, the proposed solution will include a simple web application hosted on **Google Cloud Run**. Oekoplan will provide a dataset of historical email communications along with the corresponding valid responses from a human operator. The validation UI will allow Oekoplan's team to:

- List and navigate through the provided historical emails.
    
- View the agent's decision-making process (thinking logs and extracted information).
    
- Review the extracted data structured in JSON format.
    
- Inspect the exact payload generated for the calculator API call.
    
- See the raw response returned by the pricing API.
    
- Evaluate the final output generated by the agent in the form of a draft email.
    

This phase is considered complete when the web application successfully processes the historical dataset, consistently returning correct API calls and accurate price calculations that align with the human operator baselines.

### Phase 2: Minimum Viable Product (MVP)

Once the logic is proven via the PoC web app, the core engine will be wrapped into a production-ready microservice. The proposed solution will integrate the service with Oekoplan's Microsoft 365 environment. The MVP will monitor a specific inbox (e.g., info@ or a dedicated test address), process incoming emails, and save a generated reply into the "Drafts" folder. This keeps a human in the loop to ensure quality while providing immediate relief to the sales team. The solution will be deployed securely on Google Cloud Run.

### Reliability & Confidence Thresholds

- **Confidence Scoring:** For every inquiry processed, the AI Agent will generate a "Confidence Score" (0–100%).
    
- **Automated Fallback:** > * High Confidence (>85%): The system automatically creates a draft in the M365 "Drafts" folder.    

- **Low Confidence (<85%):** The system will not create a draft but will instead flag the email with a specific category/label in Outlook (e.g., "AI-Review Required") to alert a human operator of an ambiguous request.    

- **Validation UI:** The PoC will include a simple dashboard allowing Oekoplan to review the AI’s extraction logic versus the final API price to ensure calculation transparency.**

### Phase 3: Full Product (Future Expansion)

Based on the learnings from the MVP, the agent's capabilities will be expanded. This phase will introduce a web-based chat interface integrated directly into the ePrukaz order form. The proposed solution will also implement a RAG (Retrieval-Augmented Generation) system using a vector database to allow the agent to answer general FAQ questions and process uploaded documents. If the MVP proves highly accurate, fully autonomous email replies without human intervention can be enabled.

## Out of Scopes (for PoC & MVP)

- Development or modification of Oekoplan's existing pricing API or website frontend.
    
- Implementation of complex document processing, GraphRAG, or ingestion of large regulatory knowledge bases.
    
- Fully autonomous sending of emails to customers (human-in-the-loop is required for the MVP).
    
- Integration with systems other than Microsoft 365 and the provided pricing API.

 ### Scope of Intelligence
> - **Supported Requests:** The AI is designed to handle single-property pricing inquiries.
>     
> - **Complex/Multi-Property Requests:** Inquiries involving "bulk" portfolios or non-pricing related support questions (e.g., "Where is my 2023 certificate copy?") are explicitly excluded from automated drafting and will be passed through to the manual queue.
>     
> - **Language:** The primary focus is on Czech language inquiries. Support for English or German inquiries is considered a Phase 3 expansion.
>
    

## Delivery Conditions

- The solution will be deployed in a dedicated Google Cloud Project owned by Oekoplan.
    
- All source code will be handed over via a Git repository.
    
- The delivery relies on the stability and availability of the existing ePrukaz pricing API.
    

## Expected Development Effort 

- **PoC:** 3 MDs (focusing on AI logic, API mapping, and the validation UI).
    
- **MVP:** 5 MDs following PoC approval (focusing on M365 integration and cloud deployment).
    
- **Full Product:** To be estimated after the successful rollout of the MVP.
    To be specified by additional requirements, such as brand saltiness, autonomous behavior, complex regulatory knowledge-base integration and UX (Front-end) requirements.

## Required Cooperation

- **Business/Domain Expert:** Availability of an Oekoplan representative for a few short sync sessions to explain the nuances of the pricing combinations, the YAML configuration, and to validate the AI's calculations during the PoC.
    
- **IT/System Administrator:** Assistance from Oekoplan's IT with setting up Microsoft 365 API access (App Registration, Graph API permissions) and providing access to a test email account.
    
- **Sample Data:** Provision of anonymized historical email inquiries from Oekoplan, **along with the corresponding valid responses from a human operator**, to test, tune, and validate the AI model in the PoC phase.
    
## Definitions of Done

- The PoC validation web application is developed, deployed to Google Cloud Run, and accessible for Oekoplan's review.
    
- The MVP application code is fully written, tested, and deployed to Google Cloud Run.
    
- The MVP service successfully reads emails from the agreed M365 inbox and creates accurate draft replies.
    
- Basic technical documentation (Architecture diagram, deployment steps, and prompt configuration) is provided.
    
- A handover session is completed with Oekoplan's technical and business teams.

