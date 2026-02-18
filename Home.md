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

Requests authenticated via API keys

Rate limits enforced using Redis

Routing engine selects optimal provider

Retry and failover logic ensures reliability

Token usage logged in PostgreSQL

Caching reduces repeated token consumption

This ensures high availability and operational cost efficiency.

🛠 Languages & Tools
<p> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="60"> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlalchemy/sqlalchemy-original.svg" width="60"> </p>
📂 CS691 – Spring 2026 Deliverables
🎥 Sprint 0 Presentation

View Sprint 0 Slides (PDF)

Download Sprint 0 Slides (PowerPoint)

📊 Sprint Artifacts

Sprint Burndown Charts

Deliverable 1 Completed Tasks
## CS691 – Spring 2026 Deliverables  
### Presentations (Sprint Reviews)

Watch Deliverable 1 Presentation Video (Sprint 0)

1a. [View Deliverable 1 Slides (PDF)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-0_Resilient%20LLM%20Gateway%20API%20Platform.pdf?raw=true)

1b. [Download Deliverable 1 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-0_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)

---


Team Working Agreement

[Download Team Working Agreement (DOCX)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team_Working_Agreement.docx?raw=true)

👤 Product Personas
Persona 1 – Backend / Platform Engineer

Needs reliable and vendor-agnostic LLM integration without modifying client-side code. Benefits from automatic routing, failover, and structured logging.

Persona 2 – Engineering Manager / Platform Owner

Focused on cost control, governance, and scalability. Uses token tracking, rate limiting, and cost aggregation to manage AI spending.

Persona 3 – AI Product Engineer

Requires flexible experimentation across models without infrastructure overhead. Benefits from standardized APIs and seamless provider switching.