# CineAgent: Automated Movie Commerce Agent 🎬🛒

An autonomous, conversational AI ticketing agent built using the **Google Agent Development Kit (ADK)** framework, powered by **Gemini 2.5 Flash**, and integrated with local **Universal Commerce Protocol (UCP)** and **Agent Payments (AP2)** mock merchant systems.

---

## 🚀 Overview

This repository demonstrates a complete transactional agent capability framework. The agent can take raw natural language user requests, dynamically orchestrate tool workflows to search local theatre schedules, handle checkout handshakes, and manage multi-layered transaction flows with automated human safety checkpoints.

### 🏗️ Architecture Stack
* **Core Engine:** Google Agent Development Kit (ADK) Web Client
* **LLM Orchestration:** `gemini-2.5-flash` via Google AI Studio
* **Interoperability Layers:** Universal Commerce Protocol (UCP) & Agent Payments (AP2) protocols
* **Local Backend Mock Environment:** FastAPI / Python mock merchants

---

## 🛠️ Project Structure

```text
├── agent.py          # Primary agent orchestration definitions & model instructions
├── tools.py          # Asynchronous backend protocol connector tools (discover, search, checkout)
├── merchants.py      # Local mock theater servers (Meridian at :8081, StarLight at :8082)
├── ucp.py            # Universal Commerce Protocol integration helpers
├── ap2.py            # Agent Payments protocol transactional mandate managers
├── pyproject.toml    # Dependencies manifest configuration tracking
└── .gitignore        # Explicit credential leaks block filter (.env)

💻 How to Install & Execute Locally
1. Synchronize Dependencies
Ensure you have the uv toolchain suite configured, then pull down dependencies:

uv sync
source .venv/bin/activate

2. Configure Your Secret Keys
Create a local environment configuration runtime mapping file named .env in the root repository directory:

GEMINI_API_KEY=your_alphanumeric_google_ai_studio_api_key

3. Spin Up Background Mock Servers

python merchants.py

4. Initialize the ADK Workspace Interface UI
In a clean, decoupled terminal process window, run:

adk web . --allow_origins '*'

Open your browser window panel viewport context straight to the active dashboard address link (http://127.0.0.1:8000) and input your text: "What movies are playing?"

