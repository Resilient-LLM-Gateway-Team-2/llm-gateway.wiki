📘 Resilient LLM Gateway – Team 2
Pace University – CS691 Capstone Project – Spring 2026

🚀 Project Overview

The Resilient LLM Gateway is a production-grade, unified REST API middleware designed to sit in front of multiple Large Language Model providers such as OpenAI and Anthropic.

The gateway provides resilient infrastructure by enabling:

Automatic failover between providers

Semantic caching via Redis to reduce operational cost

Granular token usage tracking in PostgreSQL

Rate limiting and API key validation

Seamless model switching without client-side code changes

This project focuses on backend engineering challenges such as smart routing, reliability, governance, and observability.

👥 Team Members
<table width="100%"> <tr> <td align="center" width="33%"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Nisarga.jpeg" width="180"><br> <b>Nisarga Vishwamanjuswamy</b><br> <i>Project Manager & Developer</i><br> nv86609n@pace.edu </td> <td align="center" width="33%"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Prachi.jpeg" width="180"><br> <b>Prachi Budhrani</b><br> <i>Data & Observability Engineer & Developer</i><br> pb78229n@pace.edu </td> <td align="center" width="33%"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Diya.jpeg" width="180"><br> <b>Diya Farakte</b><br> <i>Business Analyst & Developer</i><br> df13729n@pace.edu </td> </tr> <tr> <td align="center"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Pramodh.jpeg" width="180"><br> <b>Pramod Kumar Reddy Parvath Reddy</b><br> <i>LLM Integration Engineer & Developer</i><br> pp17587n@pace.edu </td> <td align="center"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Rohan.jpeg" width="180"><br> <b>Rohan Brahmbhatt</b><br> <i>Performance Engineer & Developer</i><br> rb28301n@pace.edu </td> <td></td> </tr> </table>
🏗 Project Design

Our implementation follows a modular middleware architecture using the Adapter Pattern to abstract different LLM providers.

Workflow:

```
Client Application
        │
        ▼
FastAPI Gateway Layer
        │
        ▼
Authentication & Rate Limiting (Redis)
        │
        ▼
Routing & Policy Engine
        │
        ▼
Provider Adapter Layer
        │
        ▼
LLM Providers (OpenAI / Anthropic)
        │
        ▼
PostgreSQL (Token & Cost Tracking)
```

🛠 Languages & Tools
<p> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlalchemy/sqlalchemy-original.svg" width="60"> </p>
📂 CS691 – Spring 2026 Deliverables

---

# 🎥 Sprint 0 Presentation

### Deliverable 1 Completed Tasks

Watch Deliverable 1 Presentation Video (Sprint 0)

1a. [View Deliverable 0 Slides (PDF)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Deliverable-0_Team-2.pdf?raw=true)

1b. [Download Deliverable 1 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-0_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)

---

# 🎥 Sprint 1 Presentation

### Deliverable 2 Completed Tasks

Watch Deliverable 2 Presentation Video (Sprint 1)

2a. [View Deliverable 2 Slides (PDF)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-1_Resilient%20LLM%20Gateway%20API%20Platform.pdf?raw=true)

2b. [Download Deliverable 2 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-1_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)

---

# ⚙️ Sprint 1 Summary

The goal of Sprint 1 was to build the **core infrastructure of the Resilient LLM Gateway** and enable reliable routing between multiple LLM providers.

### Features Implemented

• FastAPI Gateway with `/chat` endpoint  
• Provider routing engine for LLM selection  
• Automatic failover between providers  
• Redis caching for repeated prompts  
• PostgreSQL request logging and observability  

### Failover Routing

OpenAI → Gemini → MockProvider


If the primary provider fails, the gateway automatically routes the request to the next available provider.

### Cache Strategy

Redis stores responses for repeated prompts to reduce latency and cost.

Average cached response time: **~2ms**

---

# 📊 Sprint Metrics

| Metric | Value |
|------|------|
| Committed Story Points | 24 |
| Completed Story Points | 24 |
| Sprint Completion | 100% |

The team successfully completed all committed tasks for Sprint 1.

---

# 🖥 Sprint 1 Demo

The Sprint 1 demo demonstrates the **working LLM Gateway system**.

### Demo Workflow

1. Open the gateway dashboard  
   `http://localhost:8000`

2. Send a prompt using `/chat`

3. Observe provider routing

---

### Demo Screenshots

Below are screenshots from the Sprint 1 demo showing the gateway processing requests and returning responses.

#### Gateway Dashboard

![Gateway Dashboard](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-1-ss1.jpeg)

#### LLM Response Example

![LLM Response](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-1-ss2.jpeg)

---

These screenshots demonstrate the successful execution of the LLM Gateway, including request routing and response generation through the unified `/chat` API endpoint.

Team Working Agreement

[Download Team Working Agreement (DOCX)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team_Working_Agreement.docx?raw=true)

👤 Product Personas
Persona 1: The Backend / Platform Engineer (Reliability Focus)

Goals: Ensure reliable, vendor-agnostic LLM integration without requiring modifications to client-side code.

Pain Points: Dealing with inconsistent provider APIs and service downtime that breaks dependent applications.

How Resilient LLM Gateway Helps: * Provides Automatic Routing and Failover to switch providers seamlessly when a primary service fails.
Offers Structured Logging through the Data Layer for deep technical observability.

Persona 2: The Engineering Manager / Platform Owner (Governance Focus)

Goals: Maintain strict cost control, organizational governance, and infrastructure scalability.

Pain Points: Lack of centralized monitoring for AI spending and the difficulty of enforcing security policies across multiple teams.

How Resilient LLM Gateway Helps: * Implements Token Tracking and Rate Limiting via Redis to manage quotas and prevent budget overruns.
Uses Cost Aggregation in PostgreSQL to provide a unified view of AI spending across all providers.


Persona 3: The AI Product Engineer (Experimentation Focus)

Goals: Conduct flexible experimentation across various models without managing underlying infrastructure overhead.

Pain Points: Time wasted on setting up new environments and adapting code for every new LLM provider or model update.

How Resilient LLM Gateway Helps: * Provides a Standardized REST API so developers can switch between models like OpenAI and Gemini with a simple configuration change.
Leverages Semantic Caching to speed up iterative testing and reduce the costs of repetitive experimental prompts.

**Sprint Burndown Charts and Completed Tasks**

1. [Sprint 0 Completed Tasks](https://github.com/user-attachments/files/25756572/Sprint.0.pdf)
2. [Sprint 1 Completed Tasks](https://github.com/user-attachments/files/25756572/Sprint.1.pdf)

---

### 📉 Sprint 1 Burndown Chart

The burndown chart below shows the team's progress during Sprint 1.  
It tracks the remaining story points over time and illustrates how tasks were completed throughout the sprint.

![Sprint 1 Burndown Chart](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-1-burndown.jpeg)

**Sprint 1 Summary**

• Total Story Points Committed: **24**  
• Story Points Completed: **24**  
• Sprint Completion Rate: **100%**

The chart demonstrates consistent progress across the sprint and confirms that all planned tasks were successfully completed by the end of the iteration.