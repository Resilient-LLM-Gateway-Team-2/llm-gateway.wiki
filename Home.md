<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📘 Resilient LLM Gateway – Team 2</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Pace University – CS691 Capstone Project – Spring 2026</strong></p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🚀 Project Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The<span class="Apple-converted-space"> </span><strong>Resilient LLM Gateway</strong><span class="Apple-converted-space"> </span>is a production-grade, unified REST API middleware designed to sit in front of multiple Large Language Model providers such as OpenAI and Anthropic.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The gateway provides resilient infrastructure by enabling:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Automatic failover between providers</li><li>Semantic caching via Redis to reduce operational cost</li><li>Granular token usage tracking in PostgreSQL</li><li>Rate limiting and API key validation</li><li>Seamless model switching without client-side code changes</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This project focuses on backend engineering challenges such as smart routing, reliability, governance, and observability.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">👥 Team Members</h2><span style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-family: -webkit-standard; font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; display: inline !important; float: none;">&lt;table width="100%"&gt; &lt;tr&gt; &lt;td align="center" width="33%"&gt; &lt;img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Nisarga.jpeg" width="180"&gt;&lt;br&gt; &lt;b&gt;Nisarga Vishwamanjuswamy&lt;/b&gt;&lt;br&gt; &lt;i&gt;Project Manager &amp; Developer&lt;/i&gt;&lt;br&gt; nv86609n@pace.edu &lt;/td&gt; &lt;td align="center" width="33%"&gt; &lt;img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Prachi.jpeg" width="180"&gt;&lt;br&gt; &lt;b&gt;Prachi Budhrani&lt;/b&gt;&lt;br&gt; &lt;i&gt;Data &amp; Observability Engineer &amp; Developer&lt;/i&gt;&lt;br&gt; pb78229n@pace.edu &lt;/td&gt; &lt;td align="center" width="33%"&gt; &lt;img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Diya.jpeg" width="180"&gt;&lt;br&gt; &lt;b&gt;Diya Farakte&lt;/b&gt;&lt;br&gt; &lt;i&gt;Business Analyst &amp; Developer&lt;/i&gt;&lt;br&gt; df13729n@pace.edu &lt;/td&gt; &lt;/tr&gt; &lt;tr&gt; &lt;td align="center"&gt; &lt;img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Pramodh.jpeg" width="180"&gt;&lt;br&gt; &lt;b&gt;Pramod Kumar Reddy Parvath Reddy&lt;/b&gt;&lt;br&gt; &lt;i&gt;LLM Integration Engineer &amp; Developer&lt;/i&gt;&lt;br&gt; pp17587n@pace.edu &lt;/td&gt; &lt;td align="center"&gt; &lt;img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Rohan.jpeg" width="180"&gt;&lt;br&gt; &lt;b&gt;Rohan Brahmbhatt&lt;/b&gt;&lt;br&gt; &lt;i&gt;Performance Engineer &amp; Developer&lt;/i&gt;&lt;br&gt; rb28301n@pace.edu &lt;/td&gt; &lt;td&gt;&lt;/td&gt; &lt;/tr&gt; &lt;/table&gt;</span><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🏗 Project Design</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Our implementation follows a modular middleware architecture using the<span class="Apple-converted-space"> </span><strong>Adapter Pattern</strong><span class="Apple-converted-space"> </span>to abstract different LLM providers.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Workflow</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>Client Application
        │
        ▼
FastAPI Gateway Layer
        │
        ▼
Authentication &amp; Rate Limiting (Redis)
        │
        ▼
Routing &amp; Policy Engine
        │
        ▼
Provider Adapter Layer
        │
        ▼
LLM Providers (OpenAI / Gemini / Anthropic)
        │
        ▼
PostgreSQL (Token &amp; Cost Tracking)
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🛠 Languages &amp; Tools</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Backend:</strong><span class="Apple-converted-space"> </span>Python, FastAPI, OpenAI API, Google Gemini API, Anthropic API, PostgreSQL, Redis, Docker, SQLAlchemy</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Frontend:</strong><span class="Apple-converted-space"> </span>HTML, CSS, JavaScript, React.js, Fetch API / Axios</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Platform:</strong><span class="Apple-converted-space"> </span>VS Code, GitHub</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">👤 Product Personas</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Persona 1: Backend / Platform Engineer (Reliability Focus)</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Alex Chen</strong><span class="Apple-converted-space"> </span>— Senior Backend / Platform Engineer, Seattle, USA</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Goals:</strong><span class="Apple-converted-space"> </span>Enable vendor-agnostic LLM integration, maintain high reliability, provide a stable API for internal teams, improve monitoring and observability.</li><li><strong>Frustrations:</strong><span class="Apple-converted-space"> </span>Inconsistent provider APIs, service downtime, difficulty tracking token usage and costs, switching providers requires code changes.</li><li><strong>How the Gateway Helps:</strong><span class="Apple-converted-space"> </span>Automatic routing &amp; failover, unified API, structured logging, usage tracking, provider abstraction.</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Persona 2: Engineering Manager / Platform Owner (Governance Focus)</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Anthony Blanc</strong><span class="Apple-converted-space"> </span>— Engineering Manager / Platform Owner, Austin, USA</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Goals:</strong><span class="Apple-converted-space"> </span>Maintain strict cost control, ensure secure and governed access, monitor usage across teams, support scalable infrastructure.</li><li><strong>Frustrations:</strong><span class="Apple-converted-space"> </span>Lack of centralized visibility into AI spending, hard to enforce security policies, risk of unexpected cost spikes.</li><li><strong>How the Gateway Helps:</strong><span class="Apple-converted-space"> </span>Token tracking &amp; rate limiting (Redis), cost aggregation (PostgreSQL), centralized monitoring, policy enforcement.</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Persona 3: AI Product Engineer (Experimentation Focus)</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Kate Kim</strong><span class="Apple-converted-space"> </span>— AI Product Engineer, San Francisco, USA</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Goals:</strong><span class="Apple-converted-space"> </span>Experiment with multiple LLM models easily, switch models without major code changes, reduce development time, run cost-efficient testing.</li><li><strong>Frustrations:</strong><span class="Apple-converted-space"> </span>Time wasted setting up new integrations, frequent code changes when switching models, high costs during experimentation.</li><li><strong>How the Gateway Helps:</strong><span class="Apple-converted-space"> </span>Standardized REST API, easy model switching via configuration, semantic caching, reduced infrastructure work.</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🏛 System Architecture</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The system is organized into multiple layers:</p>
Layer | Description
-- | --
Client Layer | External applications
Gateway Layer | FastAPI request handling
Cache Layer | Redis for fast responses
Routing Layer | Provider selection and failover
Provider Layer | OpenAI, Gemini, Anthropic, MockProvider
Data Layer | PostgreSQL for logging and analytics

<h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🖥 Sprint 2 Demo Screenshots</h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Landing Page</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-2-ss1.jpeg" alt="Landing Page"></p><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Admin Sign-In Page</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-2-ss2.jpeg" alt="Admin Sign-In"></p><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Admin Dashboard and Chat Window</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-2-ss3.jpeg" alt="Admin Dashboard"></p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🔄 Sprint 2 Retrospective</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>What Went Well:</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Team collaboration and communication remained strong throughout the sprint</li><li>All 10 sprint tasks were completed within the planned timeline</li><li>Clear task ownership per team member reduced confusion and overlap</li><li>Daily standups helped surface blockers quickly and keep momentum</li><li>Sprint goals were met with consistent velocity</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>What Could Be Improved:</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Some tasks took longer than estimated due to integration complexity</li><li>Documentation could have been updated more consistently during development</li><li>More frequent code reviews mid-sprint would have reduced last-minute fixes</li><li>Better version control discipline needed across branches</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Lessons Learned:</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Early planning and clear role assignment directly improves delivery speed</li><li>Consistent communication prevents last-minute pressure and rework</li><li>Equal participation across team members strengthens overall project quality</li><li>Testing and validation should be planned alongside development, not after</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Action Items for Sprint 3:</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Define clearer acceptance criteria before sprint begins</li><li>Schedule mid-sprint internal reviews to catch issues early</li><li>Improve time estimates by breaking tasks into smaller subtasks</li><li>Implement stricter GitHub workflow and branching practices</li><li>Assign a dedicated reviewer for pull requests each week</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🖥 Live Demo</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Dashboard URL:</strong><span class="Apple-converted-space"> </span><code>http://localhost:8000</code></p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Demo Workflow</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Open the gateway dashboard in the browser</li><li>Send a prompt request using the<span class="Apple-converted-space"> </span><code>/chat</code><span class="Apple-converted-space"> </span>endpoint</li><li>Observe the LLM failover routing:<span class="Apple-converted-space"> </span><code>OpenAI → Gemini → MockProvider</code></li><li>Send the same prompt again</li><li>Observe Redis cache hit (~2ms response time)</li><li>View request logs and latency metrics recorded in PostgreSQL</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📋 Team Working Agreement</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><a href="https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team_Working_Agreement.docx?raw=true">Download Team Working Agreement (DOCX)</a></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Key commitments:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Work divided equally among members with clear task ownership</li><li>Weekly meetings (mandatory unless prior notice given) via WhatsApp / Zoom</li><li>All deliverables completed at least 24 hours before official submission deadlines</li><li>Conflicts resolved internally first; escalated to instructor if unresolved</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📎 Sprint Deliverables</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><a href="https://github.com/user-attachments/files/25756572/Sprint.0.pdf">Sprint 0 Completed Tasks (PDF)</a></li><li><a href="https://github.com/user-attachments/files/25756572/Sprint.1.pdf">Sprint 1 Completed Tasks (PDF)</a></li></ol># 📘 Resilient LLM Gateway – Team 2
**Pace University – CS691 Capstone Project – Spring 2026**

---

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

<table width="100%">
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Nisarga.jpeg" width="180"><br>
      <b>Nisarga Vishwamanjuswamy</b><br>
      <i>Project Manager & Developer</i><br>
      nv86609n@pace.edu
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Prachi.jpeg" width="180"><br>
      <b>Prachi Budhrani</b><br>
      <i>Data & Observability Engineer & Developer</i><br>
      pb78229n@pace.edu
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Diya.jpeg" width="180"><br>
      <b>Diya Farakte</b><br>
      <i>Business Analyst & Developer</i><br>
      df13729n@pace.edu
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Pramodh.jpeg" width="180"><br>
      <b>Pramod Kumar Reddy Parvath Reddy</b><br>
      <i>LLM Integration Engineer & Developer</i><br>
      pp17587n@pace.edu
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/docs/Rohan.jpeg" width="180"><br>
      <b>Rohan Brahmbhatt</b><br>
      <i>Performance Engineer & Developer</i><br>
      rb28301n@pace.edu
    </td>
    <td></td>
  </tr>
</table>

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

## 👤 Product Personas

### Persona 1: Backend / Platform Engineer (Reliability Focus)
**Alex Chen** — Senior Backend / Platform Engineer, Seattle, USA

- **Goals:** Enable vendor-agnostic LLM integration, maintain high reliability, provide a stable API for internal teams, improve monitoring and observability.
- **Frustrations:** Inconsistent provider APIs, service downtime, difficulty tracking token usage and costs, switching providers requires code changes.
- **How the Gateway Helps:** Automatic routing & failover, unified API, structured logging, usage tracking, provider abstraction.

### Persona 2: Engineering Manager / Platform Owner (Governance Focus)
**Anthony Blanc** — Engineering Manager / Platform Owner, Austin, USA

- **Goals:** Maintain strict cost control, ensure secure and governed access, monitor usage across teams, support scalable infrastructure.
- **Frustrations:** Lack of centralized visibility into AI spending, hard to enforce security policies, risk of unexpected cost spikes.
- **How the Gateway Helps:** Token tracking & rate limiting (Redis), cost aggregation (PostgreSQL), centralized monitoring, policy enforcement.

### Persona 3: AI Product Engineer (Experimentation Focus)
**Kate Kim** — AI Product Engineer, San Francisco, USA

- **Goals:** Experiment with multiple LLM models easily, switch models without major code changes, reduce development time, run cost-efficient testing.
- **Frustrations:** Time wasted setting up new integrations, frequent code changes when switching models, high costs during experimentation.
- **How the Gateway Helps:** Standardized REST API, easy model switching via configuration, semantic caching, reduced infrastructure work.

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
- Basic monitoring (response, latency, token usage)

---

## 📂 CS691 – Spring 2026 Deliverables

---

## 🎥 Sprint 0 Presentation

### Deliverable 1 Completed Tasks

- [[View Deliverable 0 Slides (PDF)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Deliverable-0_Team-2.pdf?raw=true)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Deliverable-0_Team-2.pdf?raw=true)
- [[Download Deliverable 1 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-0_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-0_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)

---

## 🎥 Sprint 1 Presentation

### Deliverable 2 Completed Tasks

- [[View Deliverable 2 Slides (PDF)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-1_Resilient%20LLM%20Gateway%20API%20Platform.pdf?raw=true)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-1_Resilient%20LLM%20Gateway%20API%20Platform.pdf?raw=true)
- [[Download Deliverable 2 Slides (PowerPoint)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-1_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team-2_Sprint-1_Resilient%20LLM%20Gateway%20API%20Platform.pptx?raw=true)

---

## ⚙️ Sprint 1 Summary

The goal of Sprint 1 was to build the **core infrastructure of the Resilient LLM Gateway** and enable reliable routing between multiple LLM providers.

### Features Implemented

- FastAPI Gateway with `/chat` endpoint
- Provider routing engine for LLM selection
- Automatic failover between providers
- Redis caching for repeated prompts
- PostgreSQL request logging and observability

### Failover Routing

```
OpenAI → Gemini → MockProvider
```

If the primary provider fails, the gateway automatically routes the request to the next available provider.

### Cache Strategy

Redis stores responses for repeated prompts to reduce latency and cost.
Average cached response time: **~2ms**

### 📊 Sprint 1 Metrics

| Metric | Value |
|--------|-------|
| Committed Story Points | 24 |
| Completed Story Points | 24 |
| Sprint Completion | 100% |
| Team Velocity | 24 pts/sprint |
| Sprint Duration | 2 weeks |
| Blockers Resolved | 2 |

### 📉 Sprint 1 Burndown Chart

![Sprint 1 Burndown Chart](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-1-burndown.jpeg)

### 🖥 Sprint 1 Demo Screenshots

#### Gateway Dashboard
![Gateway Dashboard](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-1-ss1.jpeg)

#### LLM Response Example
![LLM Response](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-1-ss2.jpeg)

---

## ⚙️ Sprint 2 Summary

The goal of Sprint 2 was to build **observability, security, and the user-facing frontend** on top of the core gateway infrastructure.

### Features Implemented

- PostgreSQL request logging system (provider, latency, status, timestamp)
- Token usage and cost tracking per request
- Redis connection and health check endpoint
- Rate limiting per API key (429 on limit exceeded)
- Admin login authentication system
- Frontend chat interface for user interaction
- Admin dashboard displaying request logs and metrics
- Enhanced retry mechanism with exponential backoff
- Improved fallback logic between providers
- API key storage and validation system
- Redis caching integration for repeated prompts

### Sprint 2 Backlog

| Story ID | User Story | Owner | Story Points | Acceptance Criteria |
|----------|-----------|-------|--------------|---------------------|
| US6 | Implement request logging system in PostgreSQL | Nisarga | 5 | All API requests stored with provider, latency, status, and timestamp |
| US7 | Implement token usage and cost tracking | Rohan | 5 | Each request logs input/output tokens and estimated cost |
| US8 | Setup Redis connection and health check | Diya | 3 | Redis connects successfully and health endpoint returns status |
| US9 | Implement rate limiting per API key using Redis | Prachi | 4 | Requests exceeding limit return 429 error |
| US10 | Develop admin login authentication system | Pramodh | 4 | Only authorized users can access dashboard |
| US11 | Build frontend chat interface for user interaction | Diya | 5 | Users can send prompts and receive responses via UI |
| US12 | Display request logs and metrics on dashboard | Prachi | 4 | Dashboard shows latency, provider, and usage data |
| US13 | Enhance retry mechanism with backoff strategy | Pramodh | 3 | Failed requests retry automatically with delay |
| US14 | Improve fallback logic between providers | Rohan | 3 | System switches provider on failure without user interruption |
| US15 | Implement API key storage and validation system | Nisarga | 4 | Requests without valid API key are rejected |
| US16 | Integrate caching mechanism for repeated prompts | Prachi | 4 | Repeated prompts return cached response with reduced latency |

### User Story & Acceptance Criteria (Sprint 2)

**User Story:**
> As a backend/platform engineer, I want the LLM gateway to provide reliable and fault-tolerant access to multiple AI providers so that my applications remain available even if a provider fails.

**Acceptance Criteria:**
- Given multiple LLM providers are configured, when a request is made, then the gateway routes it to the appropriate provider based on predefined rules.
- Given the primary provider fails or times out, when the request is processed, then the system automatically retries or switches to a fallback provider.
- Given a request is processed, when the gateway handles it, then it logs request details, latency, and errors for observability.
- Given the system is running, when requests are made, then the gateway ensures high availability with minimal downtime.
- Given multiple providers are available, when switching occurs, then no changes are required on the client-side application.

### 📊 Sprint 2 Metrics

| Metric | Value |
|--------|-------|
| Committed Story Points | 44 |
| Completed Story Points | 44 |
| Sprint Completion | 100% |
| Sprint Duration | 2 weeks |

### 🖥 Sprint 2 Demo Screenshots

#### Landing Page
![Landing Page](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-2-ss1.jpeg)

#### Admin Sign-In Page
![Admin Sign-In](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-2-ss2.jpeg)

#### Admin Dashboard and Chat Window
![Admin Dashboard](https://raw.githubusercontent.com/Resilient-LLM-Gateway-Team-2/llm-gateway/main/sprint-2-ss3.jpeg)

### 🔄 Sprint 2 Retrospective

**What Went Well:**
- Team collaboration and communication remained strong throughout the sprint
- All 10 sprint tasks were completed within the planned timeline
- Clear task ownership per team member reduced confusion and overlap
- Daily standups helped surface blockers quickly and keep momentum
- Sprint goals were met with consistent velocity

**What Could Be Improved:**
- Some tasks took longer than estimated due to integration complexity
- Documentation could have been updated more consistently during development
- More frequent code reviews mid-sprint would have reduced last-minute fixes
- Better version control discipline needed across branches

**Lessons Learned:**
- Early planning and clear role assignment directly improves delivery speed
- Consistent communication prevents last-minute pressure and rework
- Equal participation across team members strengthens overall project quality
- Testing and validation should be planned alongside development, not after

**Action Items for Sprint 3:**
- Define clearer acceptance criteria before sprint begins
- Schedule mid-sprint internal reviews to catch issues early
- Improve time estimates by breaking tasks into smaller subtasks
- Implement stricter GitHub workflow and branching practices
- Assign a dedicated reviewer for pull requests each week

---

## 🖥 Live Demo

**Dashboard URL:** `http://localhost:8000`

### Demo Workflow

1. Open the gateway dashboard in the browser
2. Send a prompt request using the `/chat` endpoint
3. Observe the LLM failover routing: `OpenAI → Gemini → MockProvider`
4. Send the same prompt again
5. Observe Redis cache hit (~2ms response time)
6. View request logs and latency metrics recorded in PostgreSQL

---

## 📋 Team Working Agreement

[[Download Team Working Agreement (DOCX)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team_Working_Agreement.docx?raw=true)](https://github.com/Resilient-LLM-Gateway-Team-2/llm-gateway/blob/main/docs/Team_Working_Agreement.docx?raw=true)

Key commitments:
- Work divided equally among members with clear task ownership
- Weekly meetings (mandatory unless prior notice given) via WhatsApp / Zoom
- All deliverables completed at least 24 hours before official submission deadlines
- Conflicts resolved internally first; escalated to instructor if unresolved

---

## 📎 Sprint Deliverables

1. [[Sprint 0 Completed Tasks (PDF)](https://github.com/user-attachments/files/25756572/Sprint.0.pdf)](https://github.com/user-attachments/files/25756572/Sprint.0.pdf)
2. [[Sprint 1 Completed Tasks (PDF)](https://github.com/user-attachments/files/25756572/Sprint.1.pdf)](https://github.com/user-attachments/files/25756572/Sprint.1.pdf)