<img src="assets/banner.svg" alt="Documents turned into vectors, searched, and used for an answer" width="100%">

# RAG with LangChain, OpenAI and Chroma

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Chroma](https://img.shields.io/badge/Chroma-E0662F?style=flat-square)
![uv](https://img.shields.io/badge/uv-5B2A86?style=flat-square&logo=uv&logoColor=white)

Four notebooks that build Retrieval-Augmented Generation (RAG) step by step: first with plain text, then with PDFs, then with a vector store saved on disk.

**RAG in one line:** find the relevant passages in your own documents first, then give them to the model so it answers from them.

```mermaid
flowchart LR
    d[/"Text or PDF"/] --> c[Chunks] --> e[Embeddings] --> v[("Chroma<br/>vector store")]
    q([Question]) --> qe[Embedding] --> v
    v -->|"top 3 chunks"| l["gpt-5-nano"]
    l --> a([Answer])
    classDef key fill:#F2B84B,stroke:#F2B84B,color:#10182B,font-weight:bold
    classDef warn stroke:#F2B84B,stroke-width:2px,stroke-dasharray:5 4
    class v key
```

## Notebooks

Run them in this order.

| Notebook | What it adds |
|---|---|
| [1.0 RAG_with_own_text](1.0%20RAG_with_own_text.ipynb) | The full RAG flow on a short text, with an in-memory store |
| [2.0 RAG_with_pdf](2.0%20RAG_with_pdf.ipynb) | Loads a PDF and sets custom metadata |
| [3.0 RAG_local_persist](3.0%20RAG_local_persist.ipynb) | Saves the vectors to disk in `VectorStore/`, then opens a saved store |
| [4.0 RAG_Add_Docs](4.0%20RAG_Add_Docs.ipynb) | Adds a second PDF to an existing store in `Vector/` |

**Models:** `gpt-5-nano` for answers and `text-embedding-3-small` for embeddings.

## Setup

You need Python 3.14, [uv](https://docs.astral.sh/uv/) and an OpenAI API key. On a Mac, use macOS 14 or later with Apple silicon.

```bash
git clone https://github.com/srimohit/RAG.git
cd RAG
uv sync
cp .env.example .env      # then add your OpenAI key
```

Open a notebook in VS Code or Jupyter, select the `.venv` kernel and run the cells from top to bottom. The notebooks call the OpenAI API, which is a paid service. `.env` is git-ignored; never commit it.

## What is in the repo

| Path | Content |
|---|---|
| `fabric-onelake.pdf`, `fabric-admin.pdf` | Microsoft Fabric documentation used as source documents |
| `VectorStore/` | Saved store with the OneLake PDF |
| `Vector/` | Saved store with the Fabric admin PDF |
| `RAG/`, `RAG.docx` | Notes on RAG: types, chunking, embeddings, evaluation and challenges |

Running notebook 4.0 again adds the same chunks to `Vector/` a second time, so use a fresh folder if you want to repeat it.

## Next step

[langgraph-agent](https://github.com/srimohit/langgraph-agent) builds on these notebooks. It checks whether the retrieved passages are relevant, retries with a better query, and says "not found" instead of guessing.
