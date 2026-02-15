# TrustLens
### Privacy‑First Productivity & Security Intelligence Platform

TrustLens is an AI‑powered productivity and security system designed for modern remote and hybrid workplaces. It provides meaningful work insights while enforcing organizational policies — without invasive monitoring.

Built for enterprise environments and hackathon deployment, TrustLens combines local AI processing, real‑time security enforcement, and cloud analytics dashboards.

---

## 🚀 Overview

Traditional monitoring tools rely on intrusive surveillance, while security tools lack work context. TrustLens bridges this gap by:

- Capturing safe activity metadata locally
- Generating AI‑powered daily work summaries
- Detecting risky behavior in real time
- Syncing only aggregated insights to the cloud

Privacy‑first design ensures that sensitive data never leaves the device.

---

## ✨ Key Features

### Productivity Intelligence
- Daily AI work summaries
- Focus vs interruption analysis
- Context reconstruction
- Project activity tracking

### Security & Policy Enforcement
- Policy rule engine
- Clipboard and file leak detection
- Unsafe action blocking
- Controlled screen freeze for critical violations

### Dashboards & Insights
- Employee self‑view
- Manager analytics
- Security monitoring
- Work trend visualization

---

## 🧠 Architecture

TrustLens follows a modular architecture:

1. **Local Activity Capture**
   - File metadata
   - App usage
   - Focus tracking

2. **AI Summarization Engine**
   - Gemini API / Replaceable LLM layer
   - Daily summaries and insights

3. **Security Policy Engine**
   - Real‑time rule enforcement
   - Risk detection

4. **Cloud Layer**
   - Encrypted sync
   - Analytics dashboard
   - Policy management

Privacy Boundary:
Only aggregated metrics and AI summaries are uploaded.

---

## 🛠️ Tech Stack

**Local Agent**
- Node.js / Python
- OS-level APIs
- SQLite

**AI Layer**
- Gemini API (initial)
- Replaceable with AWS Bedrock or local models

**Cloud**
- FastAPI / Node.js
- PostgreSQL / RDS
- React Dashboard
- Docker

**Security**
- Policy engine (YAML rules)
- Encryption & monitoring

---

## 🔄 Workflow

1. Employee works normally.
2. Activity Capture Service collects metadata.
3. AI engine generates summaries and insights.
4. Security engine checks actions against policies.
5. Aggregated data syncs securely to the cloud.
6. Dashboards present analytics to stakeholders.

---

## 🔐 Privacy Principles

- No keystroke logging
- No screenshots
- No file content tracking
- Local‑first processing
- Encrypted cloud sync

---

## 📂 Project Structure (Example)

