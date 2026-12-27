# CrewAI Knowledge & Memory Experiments

Hands-on experiments with [CrewAI](https://crewai.com), a framework for building LLM agents, focused on one question:
**how do you give an agent knowledge and memory beyond its prompt?**

Each project builds an "About User" agent powered by **Google Gemini** that answers questions about a user
(for example "What city does John live in and how old is he?") using facts that are *not* in the prompt.

| Folder | What it explores |
|---|---|
| [`knowledge_agent/`](knowledge_agent) | **Knowledge sources:** the agent reads facts from a text file (`knowledge/data1.txt`) attached to the crew. |
| [`knowledge1/`](knowledge1) | **Knowledge with custom embeddings:** the same idea, embedding the knowledge file with Google's `text-embedding-004` model for retrieval. |
| [`memory_implement/`](memory_implement) | **Memory:** short-term memory (a RAG store of embeddings) and long-term memory (SQLite), so the crew can reuse what it learned in earlier runs. |

These experiments led to [MemoryBot](https://github.com/MuneebBaig71/memorybot), a personalised agent built on the same ideas.

## Tech stack

Python · CrewAI · Google Gemini (1.5 Flash / 1.5 Pro) · Google embeddings · SQLite · uv

## Run a project

From inside a project folder (for example `memory_implement/`):

1. Add `GEMINI_API_KEY=...` to a `.env` file.
2. Install dependencies with `crewai install` (or `uv sync`).
3. Run the project's `main.py`.

Memory files are created locally on the first run and are not stored in this repo.
