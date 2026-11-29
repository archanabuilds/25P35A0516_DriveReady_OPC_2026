# Day 5 – Travel Agent with Memory and RAG

## Project Overview
This project extends a Travel and Tour Booking Assistant with Retrieval-Augmented Generation (RAG) and conversation memory.

## Technologies Used
- Python
- Google Colab
- Groq LLM (`openai/gpt-oss-20b`)
- LangChain
- LangGraph
- ChromaDB

## Features
- Travel FAQ retrieval using ChromaDB
- Semantic search through the travel knowledge base
- LLM-powered responses using Groq
- Conversation memory using LangGraph's InMemorySaver
- Separate conversation threads for different customers
- Handling of questions not covered by the knowledge base

## Workflow
1. Customer asks a travel-related question.
2. The agent uses the FAQ search tool to retrieve relevant information.
3. The LLM generates an answer based on the retrieved information.
4. LangGraph maintains conversation history using thread IDs.

## Testing
The project includes tests for FAQ retrieval, follow-up questions, separate customer sessions, and unknown questions.

## Limitations
Conversation memory uses InMemorySaver and is temporary. It is cleared when the runtime restarts. Persistent database-backed memory is not implemented.

## How to Run
1. Open the notebook in Google Colab.
2. Add `GROQ_API_KEY` to Colab Secrets.
3. Run the notebook cells in order.
4. Test the agent using the provided example questions.