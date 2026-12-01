# Telecom AI Support — Multi-Agent Demo

**▶ Live:** [gadisailahari.github.io/telecom-demo](https://gadisailahari.github.io/telecom-demo/)

An interactive front-end demo of a multi-agent customer-support system built with LangGraph. Type a question (or click a quick prompt) and watch the router hand it to the right specialist agent.

## Agent pipeline

| Agent | Role |
| --- | --- |
| Agent 0 · Router | Zero-shot LLM intent classification |
| Agent 1 · PlanAgent | Plan comparisons and recommendations |
| Agent 2 · BillingAgent | Charges, proration, payments |
| Agent 3 · TroubleshootAgent | Network and device issues, eSIM |
| Agent 4 · HandoffAgent | Human escalation with a support ticket |
| Agent 5 · GeneralAgent | Memory recall and general chat |

Around the agents: RAG over a private knowledge base (ChromaDB), short-term and long-term memory, live tool calls, and a pre-inference safety layer that redacts PII and refuses unsafe requests (try the **Ethics test** prompt).

## Try

- 📋 Compare plans · 💳 Billing question · 📶 No signal
- 🧠 Tell it your device, then ask it to recall it
- 🚫 Ethics test: ask it to do something it shouldn't
- 👤 Escalate to a human

## Stack

LangGraph · Groq LLaMA 3.1 · ChromaDB / FAISS · all-MiniLM-L6-v2 embeddings · Python back end · single-file HTML/JS front end (GitHub Pages)

Back-end code: [Telecom_multiagent](https://github.com/gadisailahari/Telecom_multiagent)
