# 🤖 LangChain RAG Agent Demo

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![Chroma](https://img.shields.io/badge/Chroma-Vector_DB-FF6F61)

A compact, from-scratch **Retrieval-Augmented Generation (RAG)** agent. It answers questions about a set of local documents — and, importantly, **refuses to make things up**: if the answer isn't in the source docs, it says so.

---

## 🧠 How It Works

```
docs/*.txt ──▶ Split into chunks ──▶ Embed ──▶ Chroma vector store
                                                      │
                 user question ──▶ retrieve top-3 relevant chunks
                                                      │
                                        LLM answers using ONLY that context
```

1. **Ingest** — every `.txt` file in [`docs/`](docs/) is loaded and split into overlapping chunks with `RecursiveCharacterTextSplitter` (500 chars, 50 overlap).
2. **Embed & index** — chunks are embedded with `OpenAIEmbeddings` and stored in a **Chroma** vector database.
3. **Retrieve** — each question pulls the **top-3** most semantically similar chunks.
4. **Grounded answer** — the retrieved context is injected into a strict prompt: *"Answer using ONLY the context below. If the answer is not in the context, say you do not know."* This guardrail is what keeps the agent from hallucinating.

All of this lives in a single readable file: [`agent.py`](agent.py).

---

## 🛠️ Tech Stack

- **Python** · **LangChain** (core, `langchain-openai`, `langchain-community`, `langchain-text-splitters`)
- **OpenAI** — `ChatOpenAI` (temperature 0) + `OpenAIEmbeddings`
- **Chroma** — local vector store
- **python-dotenv** — secrets management

---

## 🚀 Getting Started

### 1. Install dependencies
```bash
pip install langchain langchain-openai langchain-community langchain-text-splitters chromadb python-dotenv
```

### 2. Add your OpenAI key
Create a `.env` file in the project root:
```env
OPENAI_API_KEY=sk-your-key-here
```

### 3. Run the agent
```bash
python agent.py
```

You'll get an interactive prompt:
```
AI Agent ready. Type 'exit' to quit.

Ask a question: What does Geotab do?
Answer: Geotab is a global fleet intelligence company ...
```

---

## 📚 Customizing the Knowledge Base

Drop any additional `.txt` files into [`docs/`](docs/) and restart — they're automatically ingested and indexed on the next run. The two starter docs describe AI agents and Geotab as sample content.

---

## 👤 Author

**Armaan Singla** — Computer Engineering @ Queen's University
[GitHub](https://github.com/armaansingla14)
