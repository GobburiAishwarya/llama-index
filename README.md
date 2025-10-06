# Generative Search System for Insurance Policy Documents Using LlamaIndex 
                    
## Overview
This project demonstrates the development of a Retrieval-Augmented Generation (RAG) system that can intelligently answer queries from insurance policy documents. Using LlamaIndex as the retrieval framework and OpenAI models for generation, this system transforms unstructured PDF content into a searchable, conversational knowledge base.

## Objectives
- Develop an AI-powered question-answering system for insurance documents.
- Demonstrate the use of LlamaIndex in an end-to-end RAG workflow.
- Enable semantic search and generative response over policy data.
- Showcase practical application of retrieval pipelines for domain-specific text.

## System Architecture

### Workflow:
- Document Loading → Reads insurance policy PDFs
- Text Splitting → Breaks large text into smaller chunks
- Vector Indexing → Creates embeddings for semantic retrieval
- Query Engine → Matches user questions with relevant document sections
- Response Generation → Uses OpenAI LLM to create context-based answers

### Tools & Frameworks:
- LlamaIndex → Data ingestion, chunking, and vector indexing
- OpenAI GPT → Answer generation
- ChromaDB / SentenceTransformers → Vector embeddings
- pdfplumber / pypdf → PDF parsing
- Google Colab → Execution environment

## Challenges Faced:
- Handling complex PDF formatting
- Managing API key security in Colab
- Keeping up with version changes in LlamaIndex
- Optimizing chunk size for better semantic retrieval

## Acknowledgements:

This project was inspired by Upgrad session on Building LLM applications using Llamaindex
