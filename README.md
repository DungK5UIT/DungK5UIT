## Hi, I'm Dung 👋

**Software Engineer** · Java · Python · LLM Applications — Ho Chi Minh City, Vietnam

I build backend systems that keep working when things go wrong: no lost messages, no duplicate work, and a safe fallback when an AI model gets it wrong.
Final-year Information Systems student at UIT (VNU-HCM) — **available full-time now** for SWE internships and new-grad roles.

[![Email](https://img.shields.io/badge/Email-nguyenhuudung1072005%40gmail.com-1d4ed8?style=flat&logo=gmail&logoColor=white)](mailto:nguyenhuudung1072005@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nguyen%20Huu%20Dung-0a66c2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/d%C5%A9ng-nguy%E1%BB%85n-h%E1%BB%AFu-62833a316/)

---

### 🔧 What I'm working on

**AI Order-Intake System** — *freelance, in daily production since Mar 2026* · `private client project`

Turns customer chats in Zalo groups into print orders for a printing company: reads sizes, materials and quantities, quotes from the price list, prepares CMYK print files, and hands unclear cases to the right staff member.

- **Reliable ingestion** — Node.js bridge → Redis Streams (consumer groups, ack, reclaim) → Python gateway → SQLite inbox, de-duplicated by source event ID
- **Safe LLM use** — orders as a state machine with staff approval; Gemini Vision / Qwen / DeepSeek outputs validated against JSON schemas and business rules, with fallback to rules or staff
- **Shared LLM client** — Redis-based rate limiter that reserves capacity for customer traffic, retries with backoff, key rotation, per-call cost logging
- **Quality** — 680+ automated tests in GitHub Actions, a chat simulator for end-to-end testing, shadow mode, Telegram alerts

> Code is private for the client; happy to walk through the architecture in an interview.

---

### 📌 Featured project

**[Pepper Price Forecasting Platform](https://github.com/DungK5UIT/Pepper-Price-Forecasting-PlatForm)** · [Live demo](https://pepper-price-forecasting-plat-form.vercel.app)

Three services — Spring Boot 4 (Java 21), FastAPI, Next.js — on Render, Supabase PostgreSQL and Vercel, forecasting Vietnamese black pepper prices with a 10–90% uncertainty band.

- Every run back-tests gradient boosting against a naive baseline on 261 months of data — the baseline was more accurate, so the baseline ships
- Daily collection via GitHub Actions that fails loudly: two sources cross-checked, idempotent writes, `STALE` health status
- 8 Architecture Decision Records, requirements traced to test cases

---

### 🧰 Tech stack

- **Backend:** Java · Spring Boot · Spring Security · Python · FastAPI · REST APIs
- **Data:** PostgreSQL · Redis (Streams) · SQLite · Flyway
- **Infra:** Docker · GitHub Actions · Linux · GCP · Render · Vercel
- **AI:** LLM integration & evaluation · scikit-learn · pandas · TensorFlow/Keras · Claude Code · Cursor
- **Frontend:** TypeScript · Next.js · React · Tailwind CSS

---

### 📄 Research

First author — *"Enhance Agricultural Price Forecasting Across Diverse Markets: A Multivariate Causal Conv1D-LSTM Approach"*, under review at *Operations Research and Decisions*.

---

### 💼 Experience

| Role | Where | When |
|---|---|---|
| Software Engineer (Freelance) | AI order-intake system for a printing company | Mar 2026 – Present |
| Software Engineer | TechByte Technology Investment — [ytb5a.asia](https://ytb5a.asia), Spring Boot on GCP, 50+ paying users | Oct 2025 – Feb 2026 |

📫 Open to Software Engineer internships and new-grad roles — Ho Chi Minh City, Singapore or remote.
