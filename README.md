# Agentic RAG Knowledge Assistant

A source-grounded AI knowledge assistant that plans a query, retrieves relevant Markdown evidence, and returns a citation-ready answer.

## Case study

**Problem:** LLM answers can sound confident when the underlying source is missing or outdated.

**Approach:** This project separates the knowledge layer from response generation. It loads Markdown documents, splits them into passages, ranks passages with transparent token overlap, and returns the matched evidence beside the answer.

**Result:** The baseline runs offline without an API key and makes the retrieval path inspectable. It provides a clean seam for adding embeddings, a vector store, and an LLM adapter later.

## Workflow

```text
question → intent cue → lexical retrieval → evidence pack → grounded response
```

## What is implemented

- Local Markdown ingestion and paragraph-level chunking.
- Configurable top-k retrieval with overlap terms and scores.
- Evidence paths and chunk numbers in CLI output.
- Provider-agnostic boundary for future generation adapters.
- Honest fallback when no supporting evidence is found.

## Run it

```bash
python3 app.py "What skills does Tallal use for AI projects?"
```

No API key is required for the included baseline.

## Engineering decisions

- **Lexical retrieval first:** easy to audit and useful as a baseline before adding semantic search.
- **Evidence stays attached:** each result keeps its source path, chunk number, and matching terms.
- **Generation is isolated:** retrieval can be evaluated independently from any model provider.

## Limitations and next steps

The retriever uses token overlap rather than embeddings, so synonyms and paraphrases may be missed. The next iteration would add dense retrieval, retrieval tests, citation validation, and an optional LLM adapter.

## Stack

Python 3 · information retrieval · RAG architecture · CLI design

## Author

Built by **Kiani Tallal** as an AI engineering portfolio project.
