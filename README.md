# 📡 Telecom AI Support: Interface Prototype

**A chat interface showing how a team of AI agents can handle telecom customer support.**

### [▶ View the interface](https://gadisailahari.github.io/telecom-demo/)

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Claude](https://img.shields.io/badge/Claude-D97757)

## The design

```mermaid
flowchart TD
    U["👤 Customer message"] --> R{"Router<br/>What do they need?"}
    R --> P["📋 Plans"]
    R --> B["💳 Billing"]
    R --> T["📶 Troubleshooting"]
    R --> G["🧠 General and memory"]
    R --> H["🙋 Human handoff"]
    R --> X["🚫 Unsafe request refused"]
    KB[("Support knowledge base")] --> P
    KB --> B
    KB --> T
    H --> K["Support ticket"]

    classDef user fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef data fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    class U,R user
    class P,B,T,G ai
    class KB,K data
    class H,X stop
```

## What it shows

- Which agent handles each message
- Customer details remembered during the chat
- Handoff to a person when identity checks are needed
- Refusal of unsafe requests, such as SIM-swapping someone else's number

> **About this version:** this is a single-page prototype. One prompt simulates the agents and tickets, and live replies need an API connection that the public page does not include.
