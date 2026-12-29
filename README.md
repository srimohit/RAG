# RAG with LangChain, OpenAI and Chroma

Four notebooks that build Retrieval-Augmented Generation (RAG) step by step: first with plain text, then with PDFs, then with a vector store saved on disk.

**RAG in one line:** find the relevant passages in your own documents first, then give them to the model so it answers from them.

```
document -> chunks -> embeddings -> Chroma vector store
                                          |
question -> embedding -> similarity search (top 3 chunks) -> LLM -> answer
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
