# Resilient LLM Gateway – Team 2
Pace University – CS691 Capstone Project – Spring 2026

## Project Overview
The Resilient LLM Gateway is a production-grade middleware platform that provides a unified REST API in front of multiple Large Language Model providers such as OpenAI and Anthropic.

The gateway ensures:
- Automatic failover
- Smart routing
- Cost tracking
- Token usage monitoring
- Rate limiting
- Redis-based caching
- Full observability

Our goal is to treat LLMs as production infrastructure rather than simple API calls.

---

## Problem Statement
Direct integration with a single LLM provider introduces:
- Vendor lock-in
- Outage risks
- Unpredictable costs
- Lack of visibility
- Scalability challenges

Our gateway solves these issues through centralized orchestration.

---

## High-Level Architecture

Client Applications  
↓  
LLM Gateway (FastAPI)  
↓  
Routing & Policy Engine  
↓  
Provider Adapters (OpenAI / Anthropic)  
↓  
PostgreSQL (Usage Tracking) + Redis (Caching)

---

## Core Features
- Unified REST Endpoints (/chat, /summarize, /classify)
- Adapter Pattern for provider abstraction
- Retry & Failover Mechanism
- Token Usage Tracking
- Cost Calculation Engine
- Redis Semantic Caching
- Rate Limiting
- Observability & Logging

---

## Team Structure
- Nisarga Vishwamanjuswamy – Project Manager & Developer
- Prachi Budhrani – Data & Observability Engineer & Developer
- Diya Farakte – Business Analyst & Developer
- Pramod Kumar Reddy Parvath Reddy– LLM Integration Engineer & Developer
- Rohan Brahmbhatt – Performance Engineer & Developer
