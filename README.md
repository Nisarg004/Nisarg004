<!-- Header -->
<p align="center">
  <img src="assets/header.svg" width="100%" alt="Nisarg Jolapara, AI Engineer" />
</p>

<p align="center">
  <img src="assets/tagline.svg" width="760" alt="I build agents that work outside the demo. Grounded perception, safe execution, evals that decide what ships." />
</p>

<p align="center">
  <a href="https://linkedin.com/in/nisarg-jolapara4"><img src="https://img.shields.io/badge/LinkedIn-nisarg--jolapara4-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:nisargrj2005@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Gurugram%2C%20India-2c5364?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Gurugram, India" />
</p>

---

## 👋 About me

I'm an **AI Engineer** who builds agentic systems: agents that see the screen, plan, act on real software and know when to stop and ask. My work focuses on the things that make an agent usable outside a demo:

- 🧭 **Grounded perception**: reading real UIs through accessibility trees, the browser DOM and vision
- 🛡️ **Safe execution**: guardrails, confirmations, PII masking and instant human takeover
- 🧠 **Shared memory**: agents that build on what the others have learned
- 📏 **Evals as a release gate**: if the numbers get worse, it doesn't ship

<table>
<tr>
<td align="center" width="25%">🏆<br/><b>1st Place</b><br/><sub>Fetch.ai Fetch-a-thon 2026</sub></td>
<td align="center" width="25%">🥇<br/><b>Gold Medalist</b><br/><sub>BCA (AI), Rank 1 of 80</sub></td>
<td align="center" width="25%">📄<br/><b>First-author paper</b><br/><sub>Scopus-indexed, 2026</sub></td>
<td align="center" width="25%">📈<br/><b>Top 7% nationally</b><br/><sub>The Ken Case Competition</sub></td>
</tr>
</table>

---

## 📌 Pinned projects

<p align="center">
  <a href="https://github.com/Nisarg004/VoxOS"><img src="assets/pins/voxos.svg" width="49%" alt="VoxOS: voice-controlled computer-use agent for macOS" /></a>
  <a href="https://github.com/Nisarg004/Agent_Ready"><img src="assets/pins/agent-ready.svg" width="49%" alt="Agent_Ready: 1st Place, Fetch.ai Fetch-a-thon 2026" /></a>
  <a href="https://github.com/Nisarg004/NyuxAI"><img src="assets/pins/nyuxai.svg" width="49%" alt="NyuxAI: 4-agent LLM news pipeline" /></a>
  <a href="https://github.com/Nisarg004/RAG_Nykaa"><img src="assets/pins/rag-nykaa.svg" width="49%" alt="RAG_Nykaa: grounded RAG shopping assistant" /></a>
</p>

---

## 🚀 Featured project

### 🎙️ [VoxOS](https://github.com/Nisarg004/VoxOS): voice-controlled computer-use agent for macOS
<sub>**Solo** · Swift · Python · LLMs · Playwright/CDP · Apple Vision</sub>

Speak a command in **English or Hinglish** and VoxOS carries it out in real Mac apps. A Swift app senses and acts, a Python LLM planner decides, and the two talk over local IPC at **0.3 ms p95**.

| | |
|---|---|
| 👁️ **Tiered perception** | Accessibility tree → browser DOM → OCR/vision. **60/60** web tasks, **18/18** tasks on unlabeled UI |
| ✅ **Task success** | **96.9%** single-step, **100%** multi-step (39/39), **85.7%** on spoken Hinglish, on a custom harness of **250+** test cases |
| 🛡️ **Safety in the executor** | Password-field blocking, confirmations, PII masking, instant takeover: **0 unsafe actions** in 47 adversarial tests |
| 🎓 **Learns by demonstration** | Learns a task from one demonstration and replays it (**10/10** replays) |

---

## 🧩 More agent systems

<table>
<tr>
<td width="50%" valign="top">

### 🏆 [AgentReady](https://github.com/Nisarg004/Agent_Ready)
<sub>**1st Place, Fetch.ai Fetch-a-thon** · Team of 4 · Oct 2026</sub>

Three cooperating agents that **audit, test and fix** e-commerce stores for AI shoppers. Took **6/6 demo stores from 0/5 to 5/5** readiness. I owned the Redis-backed shared memory and hand-off layer.

<sub>`Python` `Fetch.ai uAgents` `Agentverse` `Redis` `Docker` `Railway`</sub>

<a href="https://youtu.be/sWj6sEMGSEk"><img src="https://img.shields.io/badge/▶%20Demo-YouTube-D7192A?style=flat-square" alt="Demo video" /></a>
<a href="https://agentready-five-rust.vercel.app"><img src="https://img.shields.io/badge/Web%20app-Live-10D98A?style=flat-square&logo=vercel&logoColor=white" alt="Web app" /></a>
<a href="https://agentverse.ai/agents/details/agent1qwl5c4d77prydcy4skseaktuwquy6qwdp68fv5fqrkdgfvx3ph9uc6w8a2v/profile"><img src="https://img.shields.io/badge/Chat-Agentverse-6C4CF1?style=flat-square" alt="Chat on Agentverse" /></a>

</td>
<td width="50%" valign="top">

### 🔗 [NyuxAI](https://github.com/Nisarg004/NyuxAI)
<sub>**Multi-agent LLM pipeline** · Solo · Aug – Oct 2026</sub>

A 4-agent pipeline with typed contracts, schema-validated outputs and self-correcting retries. Embedding filtering cut LLM input **~91%** and latency **42%**. Runs unattended with exactly-once delivery.

<sub>`TypeScript` `OpenAI API` `Zod` `PostgreSQL`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📚 [LeadBot](https://github.com/Nisarg004/leadbot)
<sub>**RAG assistant with an evaluation gate** · Solo · Apr – Aug 2026</sub>

RAG with sentence-aware chunking, vector search and cited answers, plus an eval harness (hit rate, MRR, hallucination rate) used as a release gate. Cut hallucinations from **20.8% to 0%** and rejected a change that regressed.

<sub>`Python` `Ollama` `ChromaDB`</sub>

</td>
<td width="50%" valign="top">

### 💬 [AutoStream AI](https://github.com/Nisarg004/AutoStream-AI-Agent)
<sub>**Stateful sales agent** · Solo · Apr 2026</sub>

A LangGraph agent with intent routing, retrieval and tool calling that keeps working through LLM API outages. Intent accuracy **57% → 87%** (p = 0.022), backed by **178** automated tests.

<sub>`Python` `LangGraph` `FAISS` `OpenAI API`</sub>

</td>
</tr>
</table>

---

## 🛠️ Tech stack

**Agents & LLMs**<br/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/Fetch.ai%20uAgents-1D2951?style=flat-square" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square" />
<img src="https://img.shields.io/badge/Anthropic%20API-191919?style=flat-square&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/Playwright%20%2F%20CDP-2EAD33?style=flat-square" />

**RAG & evaluation**<br/>
<img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" />
<img src="https://img.shields.io/badge/Embeddings-6E40C9?style=flat-square" />
<img src="https://img.shields.io/badge/Eval%20harnesses-2c5364?style=flat-square" />
<img src="https://img.shields.io/badge/Adversarial%20%26%20significance%20testing-2c5364?style=flat-square" />

**Languages**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" />

**Data, infra & tooling**<br/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/REST%20APIs-555555?style=flat-square" />

**Machine learning**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Computer%20Vision-5C3EE8?style=flat-square" />
<img src="https://img.shields.io/badge/Forecasting-2c5364?style=flat-square" />

---

## 💼 Experience

**Software Engineer Intern · PH Industries** <sub>Nov 2025 – Aug 2026</sub>
- Automated routing and follow-up of **150–200 customer inquiries** with n8n, saving **~12 hours** of manual work a month
- Built a seasonal demand-forecasting model for 20 products on 5 years of sales data (**~9% quarterly MAPE**)

---

## 🎓 Education

| | |
|---|---|
| **Masters' Union, Gurugram**<br/><sub>Aug 2026 – Dec 2027 (expected)</sub> | Post Graduate Program in **Applied AI & Agentic Systems**<br/>Vice President, AI & Analytics |
| **Jain University, Bengaluru**<br/><sub>2023 – 2026</sub> | BCA, Artificial Intelligence · **CGPA 9.12/10** · **Rank 1 of 80** · 🥇 University Gold Medalist |

---

## 🏅 Achievements & research

- 🏆 **1st Place, Fetch.ai Fetch-a-thon 2026**: best multi-agent workflow
- 📄 **First-author, Scopus-indexed paper (2026)**: 98.87% accuracy on Alzheimer's MRI classification with a model **8× smaller than a ViT**
- 📈 **Top 7% nationally**, The Ken Case Competition
- 📜 **Certifications**: Machine Learning Specialization (Stanford Online) · Claude Code 101 (Anthropic)

---

<p align="center">
  <b>Open to AI Engineer roles and collaborations on agentic systems.</b><br/>
  <sub>The quickest way to reach me is <a href="https://linkedin.com/in/nisarg-jolapara4">LinkedIn</a> or <a href="mailto:nisargrj2005@gmail.com">email</a>.</sub>
</p>

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="" />
</p>
