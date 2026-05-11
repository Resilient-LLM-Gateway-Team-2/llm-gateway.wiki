# Resilient LLM-Gateway - Pace University Capstone Project

---

## Project Description
[View Project Description as PDF](https://github.com/user-attachments/files/27251771/Team-2_Project.Description.pdf) | [View Project Description as Word](https://github.com/user-attachments/files/27251912/Team-2_Project.Description.docx)

## 🚀 Project Overview

The **Resilient LLM Gateway** is a production-grade, unified REST API middleware designed to sit in front of multiple Large Language Model providers such as OpenAI and Anthropic.

The gateway provides resilient infrastructure by enabling:

- Automatic failover between providers
- Semantic caching via Redis to reduce operational cost
- Granular token usage tracking in PostgreSQL
- Rate limiting and API key validation
- Seamless model switching without client-side code changes

This project focuses on backend engineering challenges such as smart routing, reliability, governance, and observability.

---

## 👥 Team Members

<table width="100%"> <tr> <td align="center" width="33%"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Nisarga.jpeg" width="180"><br> <b>Nisarga Vishwamanjuswamy</b><br> <i>Project Manager & Developer</i><br> nv86609n@pace.edu </td> <td align="center" width="33%"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Prachi.jpeg" width="180"><br> <b>Prachi Budhrani</b><br> <i>Data & Observability Engineer & Developer</i><br> pb78229n@pace.edu </td> <td align="center" width="33%"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Diya.jpeg" width="180"><br> <b>Diya Farakte</b><br> <i>Business Analyst & Developer</i><br> df13729n@pace.edu </td> </tr> <tr> <td align="center"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Pramodh.jpeg" width="180"><br> <b>Pramod Kumar Reddy Parvath Reddy</b><br> <i>LLM Integration Engineer & Developer</i><br> pp17587n@pace.edu </td> <td align="center"> <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Rohan.jpeg" width="180"><br> <b>Rohan Brahmbhatt</b><br> <i>Performance Engineer & Developer</i><br> rb28301n@pace.edu </td> <td></td> </tr> </table>

---

## 🏗 Project Design

Our implementation follows a modular middleware architecture using the **Adapter Pattern** to abstract different LLM providers.

### Workflow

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
[Team-2_Project Description.docx](https://github.com/user-attachments/files/27251890/Team-2_Project.Description.docx)

        ▼
Provider Adapter Layer
        │
        ▼
LLM Providers (OpenAI / Gemini / Anthropic)
        │
        ▼
PostgreSQL (Token & Cost Tracking)
```

---

## 🛠 Languages & Tools

**Backend:** Python, FastAPI, OpenAI API, Google Gemini API, Anthropic API, PostgreSQL, Redis, Docker, SQLAlchemy          

**Frontend:** HTML, CSS, JavaScript, React.js, Fetch API / Axios

**Platform:** VS Code, GitHub

---

## 🏛 System Architecture

The system is organized into multiple layers:

| Layer | Description |
|-------|-------------|
| **Client Layer** | External applications |
| **Gateway Layer** | FastAPI request handling |
| **Cache Layer** | Redis for fast responses |
| **Routing Layer** | Provider selection and failover |
| **Provider Layer** | OpenAI, Gemini, Anthropic, MockProvider |
| **Data Layer** | PostgreSQL for logging and analytics |

## Front-end Design
<img width="1218" height="1280" alt="WhatsApp Image 2026-05-01 at 12 46 37 PM" src="https://github.com/user-attachments/assets/742ddaa6-589e-4d52-8178-a9007db4f031" /> 
<img width="1280" height="1280" alt="WhatsApp Image 2026-05-01 at 12 46 37 PM (1)" src="https://github.com/user-attachments/assets/42fe910f-e0ff-4afa-9949-97e21377a563" />


The front-end of the Resilient LLM-Gateway web application is designed using JavaScript and ReactJS, a popular framework for building web applications. The front-end design includes the following pages:

1. Landing page of the website
2. Admin Dashboard
3. User Dashboard


### Provider Selection Strategy

Routing is determined based on task type, cost, and latency:

| Task Type | Provider |
|-----------|----------|
| Summarization / Chat | OpenAI |
| Image or multimodal tasks | Gemini |
| Deep reasoning or research | Anthropic |

If the selected provider fails, the router automatically switches to a fallback provider.

### Algorithms

1. **Provider Routing** – selects provider based on task type, cost, and availability
2. **Retry Algorithm** – retries failed requests (timeout / 429 / 5xx) N times with backoff delay
3. **Fallback Algorithm** – switches to secondary provider if primary fails after retries
4. **Rate Limiting** – limits requests per API key using Redis counters per time window
5. **Caching** – stores repeated prompt results in Redis to reduce latency and cost
6. **Usage & Cost Tracking** – records tokens in/out, model, provider, and cost estimate in PostgreSQL

---


## 📐 MVP

The Minimum Viable Product (MVP) provides the core functionality needed for a usable LLM Gateway system:

- FastAPI endpoint to process user prompts
- Integration with AI providers (OpenAI, Gemini, Mock)
- Intelligent routing and fallback between providers
- Admin login page for secure access
- Admin dashboard with chat interface
- User dashboard with chat interface
- Monitoring (response, latency, token usage)

---

## 📂 CS691 – Spring 2026 Deliverables

### Presentations (Sprint Reviews)

#### Sprint 0 

- [Download Deliverable 0 Slides (PDF)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Deliverable-0_Team-2.pdf?raw=true)
- **Demonstration Video URL:** https://youtu.be/KnOwKHAHdTs

#### Sprint 1 

- [Download Deliverable 1 Slides (PowerPoint)](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Deliverable-1_Team-2.pptx)
- **Demonstration Video URL:** https://www.youtube.com/watch?v=9rt1QpemwnU

#### Sprint 2 

- [Download Deliverable 2 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Deliverable-2_Team-2.pptx?raw=true)
- **Demonstration Video URL:** https://www.youtube.com/watch?v=XrXlZxkVO3g

#### Sprint 3

- [Download Deliverable 3 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Deliverable-2_Team-2.pptx?raw=true)
- **Demonstration Video URL:** https://youtu.be/6ozBC2lJnU4
### Sprint Burndown Charts and Completed Tasks

1. [Sprint 0 Completed Tasks](https://github.com/user-attachments/files/25756572/Sprint.0.pdf) 
2. [Sprint 1 Burndown Charts and Completed Tasks](https://github.com/user-attachments/files/27260554/Sprint.1.Charts_Tasks.pdf)
3. [Sprint 2 Burndown Charts and Completed Tasks](https://github.com/user-attachments/files/27260834/Sprint.2.Charts_Tasks.pdf)
4. [Sprint 3 Burndown Charts and Completed Tasks](https://github.com/user-attachments/files/27542468/Sprint3_Tasks_charts.pdf)

### Retrospectives

1. [Sprint 0 Retrospective](https://github.com/user-attachments/files/27260427/Sprint.0.Retrospective.pdf)
2. [Sprint 1 Retrospective](https://github.com/user-attachments/files/27260347/Sprint.1.Retrospective.pdf)
3. [Sprint 2 Retrospective](https://github.com/user-attachments/files/27260203/Sprint.2.Retrospective.pdf)
4. [Sprint 3 Retrospective](https://github.com/user-attachments/files/27542531/Sprint3_Retrospective.pdf)

### 📋 Team Working Agreement

[Team Working Agreement as Word Document](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team_Working_Agreement.docx?raw=true)

### Architecture Diagram
[System Architecture Diagram](https://github.com/user-attachments/files/27261107/System.Architecture.pdf) | [Entity Relationship Diagram](https://github.com/user-attachments/files/27261143/E-R.Diagram.pdf)

---

## Resilient LLM-Gateway Final Application Artifacts

### Final MVP Demo
[Watch LLM-Gateway Demo](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Application%20Demo.mp4) | [Click here to download mp4 file](https://github.com/user-attachments/files/27607172/Application.Demo.zip)

### Application Manuals

#### Installation Manual
[Installation Manual as PDF](https://github.com/user-attachments/files/27321531/Team-2.Deployment.Manual.pdf) | [Installation Manual as Word Document](https://github.com/user-attachments/files/27321540/Team-2.Deployment.Manual.docx)

#### API Documentation
[API Documentation as PDF](https://github.com/user-attachments/files/27447906/API.Documentation.pdf) | [API Documentation as Word Document](https://github.com/user-attachments/files/27447939/API.Documentation.docx)

#### Resilient LLM-Gateway Technical Paper
[Technical Paper as PDF](https://github.com/user-attachments/files/27321479/Team-2_Technical.Paper.pdf) | [Technical Paper as Word Document](https://github.com/user-attachments/files/27321575/Team-2_Technical.Paper.docx)

---

## Additional Project Artifacts

### Product Personas
1. [Persona 1 - Alex Chen](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Product%20Persona%201.pdf) | [Download PDF](https://github.com/user-attachments/files/27252459/Product.Persona.1.pdf)
2. [Persona 2 - Anthony Blanc](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Product%20Persona%202.pdf) | [Download PDF](https://github.com/user-attachments/files/27252580/Product.Persona.2.pdf)
3. [Persona 3 - Kate Kim](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Product%20Persona%203.pdf) | [Download PDF](https://github.com/user-attachments/files/27252659/Product.Persona.3.pdf)

### User Stories
[View User Stories as PDF](url)

### Acceptance Criteria
[View Acceptance Criteria as PDF](url)

### Application Test Cases
[View Test Cases as PDF](url)



