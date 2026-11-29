# Day 5 – Memory and RAG (Retrieval-Augmented Generation)

## Overview

Day 5 focuses on implementing **Memory and Retrieval-Augmented Generation (RAG)** to build AI applications that can retrieve information from external knowledge sources and remember conversations.

This practical includes:
1. PDF-based Question Answering using RAG.
2. A story-based PDF demonstration using `The_Little_Lantern.pdf`.
3. A Travel Agent with Conversation Memory and RAG.

## Files Included

| File | Description |
|---|---|
| `Day5_RAG_PDF_Demo.ipynb` | Demonstrates PDF text extraction, chunking, embeddings, FAISS vector search, and question answering using Groq. |
| `The_Little_Lantern.pdf` | Story PDF used as the source document for the PDF RAG demonstration. |
| `Day5_Travel_Agent_Memory_RAG.ipynb` | Implements a travel assistant with FAQ retrieval and conversation memory. |
| `Day5_tests.csv` | Contains test cases and results for evaluating the travel agent. |
| `business_facts.txt` | Contains travel business knowledge used by the FAQ retrieval system. |

## Technologies Used

- Python
- Google Colab
- Groq API – `openai/gpt-oss-20b`
- LangChain
- LangGraph
- ChromaDB
- FAISS
- Sentence Transformers
- PyMuPDF
- Pandas

## Practical 1: PDF-Based RAG Demo

This implementation allows users to ask questions about information contained in an uploaded PDF document.

### PDF Used

`The_Little_Lantern.pdf`

### Workflow

1. Upload the PDF document.
2. Extract text using PyMuPDF.
3. Divide the extracted text into smaller chunks.
4. Generate embeddings using Sentence Transformers.
5. Store embeddings in a FAISS vector index.
6. Retrieve relevant text chunks based on the user's question.
7. Generate an answer using the Groq LLM and retrieved context.

### Key Concepts

- PDF text extraction
- Text chunking
- Embeddings
- Vector similarity search
- Retrieval-Augmented Generation

## Practical 2: Travel Agent with Memory and RAG

This implementation extends a Travel and Tour Booking Assistant with a travel knowledge base and conversation memory.

### Features

- Retrieves travel-related information from a ChromaDB collection.
- Uses semantic search to find relevant FAQ information.
- Generates responses using the Groq LLM.
- Maintains conversation history using LangGraph's `InMemorySaver`.
- Uses separate thread IDs for different customer conversations.
- Handles questions that are not covered by the knowledge base.

### Workflow

1. Customer asks a travel-related question.
2. The agent calls the travel FAQ search tool.
3. ChromaDB retrieves relevant information.
4. The LLM generates a response using the retrieved context.
5. LangGraph maintains conversation history for the customer session.

## Testing

The `Day5_tests.csv` file contains test cases for:

- Travel FAQ retrieval
- Conversation memory
- Separate customer sessions
- Unknown question handling

The test results are used to evaluate the agent's performance.

## How to Run

1. Open the required notebook in Google Colab.
2. Add your `GROQ_API_KEY` to Colab Secrets.
3. Install the required dependencies.
4. Run the notebook cells in order.
5. Upload `The_Little_Lantern.pdf` when running the PDF RAG demonstration.
6. Ask questions about the story to test document-based retrieval.
7. Use the travel business knowledge base to test the Travel Agent.

## Limitations

- `InMemorySaver` stores conversation history temporarily and does not preserve it after a runtime restart.
- The PDF RAG demo answers based on the content extracted from the uploaded document.
- The Travel Agent can only provide information available in its knowledge base and connected tools.
- Live booking availability is not guaranteed unless connected to a real booking service.

## Learning Outcomes

Through this practical, I learned:

- The difference between conversation memory and knowledge retrieval.
- How embeddings represent text as numerical vectors.
- How vector databases support semantic search.
- How RAG improves LLM responses using external knowledge.
- How LangGraph manages conversation state using thread IDs.
- How to combine an LLM, retrieval tools, and memory to build an AI assistant.

---

**Course:** DriveReady OPC 2026  
**Day:** 5 – Memory and RAG
