<div align="center">

<img src="assets/banner.svg" alt="Hi, I'm Ozge. I build AI agents and the tools around them." width="100%">

**From incident-response crews to video studios: agents that do real work, with a human in the loop.**

<a href="https://github.com/ozgekaplan12?tab=repositories"><img src="https://img.shields.io/badge/Repositories-explore-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="repositories"></a>

</div>

---

## 🧠 What I work on

- **Multi-agent systems**: specialised agents that split a job, share context over a message bus and hand off to each other.
- **Human-in-the-loop AI**: agents propose, people approve. Nothing risky ships without a confirmation step.
- **LLM apps with tools**: Claude Agent SDK, Codex, MCP servers and skills that let a model act, not just chat.
- **RAG**: hybrid retrieval, rerankers and local models for answering questions over your own data.
- **Generative media**: AI-written scripts, text-to-speech, speech alignment, dubbing and rendered video.
- **AI automation**: n8n workflows that research, write and send on their own.

## 🤖 How my agents work

```mermaid
flowchart LR
    T([Trigger<br/>alert · brief · schedule]) --> P[Plan<br/>LLM]
    P --> A[Act with tools<br/>logs · metrics · browser · TTS]
    A --> K[(Memory &<br/>knowledge)]
    K --> P
    A --> H{Human<br/>approval}
    H -- approve --> D([Ship the result])
    H -- revise --> P
```

## 🚀 Featured AI projects

<table>
<tr>
<td width="50%" valign="top">

### 🎬 [Scenecraft](https://github.com/ozgekaplan12/scenecraft)
AI-directed demo video studio. Write a brief, an agent drafts the script, you approve it, and you get a rendered, voiced
and subtitled video. Slide decks, animated promos, live app recordings, clip editing and dubbing in 15 languages.
Ships its own MCP server and agent skills.

![Claude Agent SDK](https://img.shields.io/badge/Claude%20Agent%20SDK-D97757?style=flat-square&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square&logo=anthropic&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs%20TTS-000000?style=flat-square&logo=elevenlabs&logoColor=white)
![Whisper](https://img.shields.io/badge/faster--whisper-412991?style=flat-square&logo=openai&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

</td>
<td width="50%" valign="top">

### 🚨 [OnCall Agent](https://github.com/ozgekaplan12/oncall-agent)
Multi-agent incident response. An alert fires; triage, investigation and remediation agents read logs, metrics and
deploys, find the likely root cause, propose a fix from runbooks, then wait for a human to approve.

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![NATS](https://img.shields.io/badge/NATS-27AAE1?style=flat-square&logo=nats.io&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td>
</tr>
<tr>
<td valign="top">

### 📊 [RAG CSV Chatbot](https://github.com/ozgekaplan12/Rag-csv-chatbot)
Chat with a CSV file: hybrid retrieval, a reranker and a local LLM running on Ollama, with a vector store.

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Chroma](https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
<td valign="top">

### ⚙️ AI automations
[AI email automation](https://github.com/ozgekaplan12/n8n-ai-email-automation): an LLM writes and sends personalised emails.
[Lead scraper](https://github.com/ozgekaplan12/n8n-overpass-lead-scraper): collects local business leads from OpenStreetMap.

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

</td>
</tr>
<tr>
<td valign="top" colspan="2">

### 🏠 [AI Real Estate](https://github.com/ozgekaplan12/AI-Real-Estate)
A real-estate app with AI-assisted search and listings.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</td>
</tr>
</table>

## 🧰 AI stack

![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Claude Agent SDK](https://img.shields.io/badge/Agent%20SDK-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI Codex](https://img.shields.io/badge/Codex-412991?style=for-the-badge&logo=openai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

**Also:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)

## Also in my repos

A [Flutter shopping app](https://github.com/ozgekaplan12/shop_app), plus blockchain bootcamp work on the Internet Computer
(Rust and Motoko), Solana and Solidity: token transfer, NFT, donation, note ledger and DAO examples.

---

<div align="center">
<sub>Currently building agents that ship real work. Take a look around the repositories above.</sub>
</div>
