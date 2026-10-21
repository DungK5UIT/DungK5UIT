# Hi, I'm Nguyen Huu Dung 👋

**Software Engineer — Backend Systems & LLM Applications**

I build backend systems that keep working when things go wrong: no lost messages, no duplicate work, and a safe fallback when an AI model gets it wrong. Event-driven pipelines, production LLM features and services used by real customers.

📍 Ho Chi Minh City, Vietnam · 📧 nguyenhuudung1072005@gmail.com · 🔗 [LinkedIn](https://www.linkedin.com/in/dung-huu-nguyen-uit/) · ✅ **Available full-time now**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
</p>

---

### 🎯 About me

- 🎓 Final-year Information Systems student at University of Information Technology (UIT), VNU-HCM — graduating March 2027
- 🤖 Sole engineer of an **AI order-intake system in daily production** since March 2026, serving **200+ customer groups**
- 🛡️ Designed a **Redis Streams** ingestion pipeline with acknowledgement, reclaim and de-duplication — no lost or duplicated messages across crashes
- ⚡ Cut end-to-end response time from **15s → 7s** on a Spring Boot service on GCP by fixing slow queries
- 🚀 Built backend services for **50+ paying users** on [ytb5a.asia](https://ytb5a.asia)
- 🧪 **680+ automated tests** in CI on my production system; requirements traced to tests on my forecasting platform
- 🧠 Use AI-assisted engineering (Claude Code, Cursor) daily for delivery, test writing and debugging
- 📄 **First author** of a Conv1D-LSTM forecasting paper under review, advised by Dr. Cao Thi Nhan (UIT)

### 💼 Highlighted work

🔹 **AI Order-Intake System for a Printing Company** — *Mar 2026 – Present, Freelance (sole developer)* · `private client code`
Turns customer chats in Zalo groups into print orders. Node.js bridge → Redis Streams → Python workers → SQLite; orders run as a state machine with staff approval; Gemini Vision / Qwen / DeepSeek outputs are validated against JSON schemas and business rules, with fallback to rules or staff. Shared LLM client with a Redis rate limiter that reserves capacity for customer traffic.

🔹 **[Pepper Price Forecasting Platform](https://github.com/DungK5UIT/Pepper-Price-Forecasting-PlatForm)** — *Aug 2026 – Sep 2026, Personal project* · [Live demo](https://pepper-price-forecasting-plat-form.vercel.app)
Spring Boot 4 (Java 21) + FastAPI + Next.js on Render, Supabase and Vercel. Every run back-tests gradient boosting against a naive baseline on 261 months of data — the baseline was more accurate, so the baseline ships. Fail-loud daily ingestion via GitHub Actions, 8 ADRs.

🔹 **[YouTube Data Automation & SaaS Platform](https://ytb5a.asia)** — *Oct 2025 – Feb 2026, TechByte Technology Investment*
Java Spring Boot services on GCP for 50+ paying users: third-party API integrations, scheduled jobs and data pipelines; cut latency 15s → 7s.

🔹 **FSAFE — Domain Security & Threat Intelligence** — *Jun 2025 – Oct 2025, TechByte Technology Investment*
Concurrent API scanning for domain security checks; wrote automated unit test suites for bug verification.

🔹 **Agricultural Market Price Forecasting** — *May 2026 – Present, Undergraduate Researcher, UIT*
Multivariate Conv1D-LSTM model for time-series forecasting across markets; built pandas/NumPy preprocessing and validation pipelines.

### 📈 At a glance

| Metric | Result |
|---|---|
| 🏭 Production system running daily | since Mar 2026 |
| 🏢 Customer groups served | 200+ |
| ⚡ Latency reduced | 15s → 7s |
| 👥 Paying users | 50+ |
| 🧪 Automated tests | 680+ |
| 📊 Back-test history | 261 months |
| 📝 Architecture Decision Records | 8 |

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dung-huu-nguyen-uit/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:nguyenhuudung1072005@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/DungK5UIT)

📫 Open to Software Engineer internships and new-grad roles — Ho Chi Minh City, Singapore or remote.
