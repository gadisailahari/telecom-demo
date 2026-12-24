# 📡 Telecom Customer Support: Multi-Agent AI System

**A team of AI agents that answers plan, billing and network questions, remembers the customer, and hands over to a person when needed.**

### [▶ View the interface](https://gadisailahari.github.io/telecom-demo/)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

## Architecture

```mermaid
flowchart TD
    U["👤 Customer message"] --> S{"Safety check"}
    S -->|"Unsafe"| X["🚫 Refuse and explain"]
    S -->|"Safe"| R{"Router agent<br/>What do they need?"}
    R --> P["📋 Plan agent"]
    R --> B["💳 Billing agent"]
    R --> T["📶 Troubleshooting agent"]
    R --> G["🧠 General agent"]
    R --> H["🙋 Handoff agent"]
    KB[("Knowledge base<br/>ChromaDB")] --> P
    KB --> B
    KB --> T
    M[("Customer memory<br/>ChromaDB")] <--> G
    H --> K[("Support ticket<br/>SQLite")]

    classDef user fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef data fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef rule fill:#dcfce7,stroke:#16a34a,color:#14532d
    class U user
    class R,P,B,T,G,H ai
    class KB,M,K data
    class X stop
    class S rule
```

## Meet the agents

| Agent | What it handles |
|---|---|
| **Router** | Reads each message and picks the right specialist |
| **Plan** | Compares plans and recommends one |
| **Billing** | Explains charges, proration and payments |
| **Troubleshooting** | Fixes no signal, slow data and eSIM problems |
| **General** | Recalls customer details, such as their phone or plan |
| **Handoff** | Opens a ticket for a human agent |

## Engineering highlights

| Decision | Why it matters |
|---|---|
| Specialist agents, orchestrated with LangGraph | Each agent has one clear job |
| Answers grounded in a knowledge base (RAG) | Replies come from company information, not guesses |
| Short-term and long-term memory | Customers don't have to repeat themselves |
| Safety check and human handoff | Risky requests are refused, and sensitive ones go to a person |

<sub>This repo holds the web interface, which simulates the agents with a single prompt. The LangGraph system is in a private repo.</sub>
