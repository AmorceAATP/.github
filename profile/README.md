# 🔐 Amorce AATP

**The Universal Trust Protocol for AI Agents**

Make ALL AI agents accountable with cryptographic signatures. Works with ANY framework.

---

## 🚀 Quick Start

```python
# LangChain (2 lines)
from langchain_amorce import AmorceAgent
agent = AmorceAgent(llm=ChatOpenAI(), tools=[...], secure=True)

# CrewAI (1 decorator)  
from crewai_amorce import secure_crew
@secure_crew
crew = Crew(agents=[...], tasks=[...])
```

```javascript
// JavaScript/TypeScript
import { AmorceClient } from '@amorce/sdk';
const client = new AmorceClient();
```

---

## 🎯 Featured Demo

🔥 **[Agent Marketplace Demo](https://github.com/AmorceAATP/agent-marketplace-demo)** 

Watch Sarah (LangChain) and Henri (CrewAI) negotiate a $500 MacBook Pro sale with cryptographic proof at every step.

---

## 📦 Integrations

| Framework | Repo | Install |
|-----------|------|---------|
| LangChain | [langchain-amorce](https://github.com/AmorceAATP/langchain-amorce) | `pip install langchain-amorce` |
| CrewAI | [crewai-amorce](https://github.com/AmorceAATP/crewai-amorce) | `pip install crewai-amorce` |
| AutoGPT | [autogpt-amorce-plugin](https://github.com/AmorceAATP/autogpt-amorce-plugin) | Plugin |
| n8n | [n8n-amorce](https://github.com/AmorceAATP/n8n-amorce) | Community node |

---

## 🛠️ Core SDKs

- **Python**: [amorce-py-sdk](https://github.com/AmorceAATP/amorce-py-sdk) • `pip install amorce-sdk`
- **JavaScript**: [amorce-js-sdk](https://github.com/AmorceAATP/amorce-js-sdk) • `npm install @amorce/sdk`

---

## 🌐 Infrastructure

- **Console**: [amorce.io](https://amorce.io) • [Source](https://github.com/AmorceAATP/amorce-console)
- **Trust Directory**: [amorce-trust-directory](https://github.com/AmorceAATP/amorce-trust-directory)
- **Orchestrator**: [amorce](https://github.com/AmorceAATP/amorce)

---

## ✨ What Amorce Provides

- 🔐 **Ed25519 Signatures** - Cryptographic proof of every action
- 👤 **Human-in-the-Loop** - Approval gates for sensitive operations  
- ⭐ **Trust Directory** - Reputation system for agents
- 🔗 **A2A Compatible** - Works with Google's Agent-to-Agent Protocol
- 🛠️ **MCP Integration** - 80+ tools supported

---

**Building the trust infrastructure for the agent economy** 🤖⚡
