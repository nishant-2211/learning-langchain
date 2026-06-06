# Learning LangChain

A hands-on learning project covering LangChain fundamentals — from basic LLM calls to building ReAct agents with tool use.

## Chapters

### Chapter 1 — LLM Calls & Messages
- Making LLM calls directly with the Anthropic SDK
- Using LangChain's `ChatAnthropic` and `init_chat_model`
- Working with message types: `HumanMessage`, `SystemMessage`, `AIMessage`
- Structured outputs with Pydantic

### Chapter 2 — Chains
- Building chains with the `|` pipe syntax (`prompt | llm | parser`)
- `RunnableSequence` for explicit chain composition
- `RunnableParallel` for running multiple chains simultaneously
- Conditional chains for branching logic

### Chapter 3 — ReAct Agents
- Building ReAct agents with `create_agent`
- Tool creation: DuckDuckGo search, Wikipedia, and custom tools
- Streaming agent responses
- SQL database agent using `SQLDatabaseToolkit`

### Chapter 4 — RAG (Retrieval-Augmented Generation)
- Loading PDFs with `DirectoryLoader` and `PyPDFLoader`
- Splitting documents with `RecursiveCharacterTextSplitter`
- Creating embeddings with Voyage AI (`voyage-4-large`)
- Storing and querying vectors with Chroma (persistent vector store)
- Adding new documents to an existing vector store

## Tech Stack

- [LangChain](https://github.com/langchain-ai/langchain)
- [LangChain Anthropic](https://github.com/langchain-ai/langchain/tree/master/libs/partners/anthropic)
- [Anthropic Claude](https://www.anthropic.com/claude) (claude-sonnet-4-5)
- Python 3.12, [uv](https://github.com/astral-sh/uv)

## Setup

```bash
uv sync
cp .env.example .env   # add your ANTHROPIC_API_KEY
```

## Credit

Learned from the LangChain tutorial series by **[Ansh Lamba](https://www.youtube.com/@ansh_lamba)**.
