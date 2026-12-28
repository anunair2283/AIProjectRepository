🛡️ Automated IT Service Desk Incident Classifier & Triage Agent

An AI-powered AIOps triage pipeline that ingests unstructured IT support tickets and raw server syslogs, classifies infrastructure domains and ITIL severity levels (P1–P4), validates strict JSON schemas via Pydantic, and routes payloads to either human escalation queues (ServiceNow-ready) or automated remediation workflows (Ansible-ready).

🏗️ System Architecture


![System Architecture](Architecture.svg)


🛠️ Technology Stack


<img width="741" height="166" alt="image" src="https://github.com/user-attachments/assets/c98f39b6-116f-4f67-b9ec-9960eb24566c" />



✨ Key Engineering Features

• Prompt Injection Guardrails: Wraps untrusted ticket descriptions and raw syslogs in <ticket> XML delimiters with explicit system-level boundaries to prevent embedded log commands from overriding triage rules.
• Deterministic JSON Output: Uses Pydantic BaseModel schemas (Literal types and field descriptions) to guarantee downstream automation compatibility.
• Human-in-the-Loop Governance: Separates critical/high-impact incidents (P1/P2) into escalation_queue.json for manual review while routing low-risk incidents (P3/P4) into auto_remediation.json.
• Interactive Operations Dashboard: Includes a two-tab Streamlit web application for real-time single-ticket diagnostics and batch CSV processing.

🚀 How to Run Locally

1. Clone the repository:bash
git clone https://github.com/<your-username>/ai-it-incident-triage-agent.git
cd ai-it-incident-triage-agent
Use code with caution.
2. Install dependencies:bash
pip install -r requirements.txt
Use code with caution.
3. Set your API key:bash
export GEMINI_API_KEY="your_api_key_here"
Use code with caution.
4. Launch the Streamlit dashboard:bash
streamlit run app.py
Use code with caution.

📂 Repository Structure

• app.py — Standalone Streamlit web application with single-ticket and batch CSV triage.
• IT_Triage_Agent.ipynb — End-to-end Google Colab notebook covering dataset creation, schema testing, and batch processing.
• tickets.csv — Sample dataset of 15 realistic IT infrastructure alerts (network, server, database, security, access).
• escalation_queue.json — Sample validated JSON output for P1/P2 human escalations.
• auto_remediation.json — Sample validated JSON output for P3/P4 automated workflows.
• requirements.txt — Python package dependencies.

📸 Dashboard Preview

![Dashboard_SingleTicket](dashboard_singleticket.png)

![Dashboard_BatchTicket](Dashboard_batch.png)

