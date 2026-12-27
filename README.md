# Hey, I'm Sabiq 👋

**AI engineer in progress, automation engineer by trade.** I build LLM systems that check their own work, because the model won't do it for you.

<p align="center">
  <img src="./gif.gif" alt="Pixel art of someone coding at a desk at night" />
</p>
I got here through RPA: UiPath bots, SAP screens and business processes held together by one spreadsheet nobody dares touch. It taught me that the happy path is the easy part. Now I bring that same suspicion to agents and RAG.

## Stuff I've built

### 📚 [HALO](https://github.com/lunatictiol/halo)
Ask it something about 1,000 arXiv papers. It answers with the paper, section and page, or tells you it doesn't know. If the evidence looks weak, it rewrites the query and tries again.

It gets **84% of 2,891 benchmark questions right**, running on a 6 GB laptop GPU. The same 8B model writes and grades the answers, so take that with some salt. The README covers the caveats.

`LangGraph` `Qdrant` `BM25 + reranking` `FastAPI` `Ollama`

### 🗃️ [SQL LLM Agent](https://github.com/lunatictiol/sql-llm-agent)
Plain English in, PostgreSQL out. One model writes the query and a second one tries to reject it: made-up columns, dodgy joins and anything that isn't a `SELECT` get blocked.

`LangChain` `DSPy` `FastAPI` `Streamlit` `PostgreSQL`

### 🛡️ [StoreGuard AI](https://github.com/lunatictiol/storeguard-ai)
Checks a mock online store every 5 minutes, spots odd prices, bad ratings and dead stock, works out a likely cause, then posts it to Discord.

`LangGraph` `n8n` `FastAPI` `Ollama`

### ⚔️ [LLM Battle Arena](https://github.com/lunatictiol/llm-battle-arena)
Two local models invent wizards and fight each other with spells. Llama plays it safe. Mistral opens with the most expensive fireball it can afford. Still in development, and entirely necessary.

`React` `FastAPI` `Ollama`

## What I work with
<p align="center">
  <img src="./languages.png" alt="Pixel art of someone coding at a desk at night" />
</p>

| | |
|---|---|
| **Most days** | Python · LangGraph · LangChain · Ollama · n8n · UiPath |
| **When the project needs it** | FastAPI · Go · Docker · PostgreSQL · Azure Functions · Azure Pipelines |
| **Next on the list** | MCP servers · LoRA fine-tuning · vLLM · Terraform |

## Come say hi

I'm always up for talking about agents, evals, or why your RAG pipeline is probably lying to you.

[LinkedIn](https://www.linkedin.com/in/sabiq-aijaz) · [Portfolio](https://www.sabiq-aijaz.in) · [Blog](https://medium.com/@bhatsabiq9) · [Email](mailto:bhatsabiq9@gmail.com)
