# Day 6 – LangGraph and Multi-Agent Orchestration

## Overview

Day 6 focuses on LangGraph, a framework for building structured AI agent workflows and multi-agent systems.

The practical explores how nodes, edges, shared state, and conditional routing work together to coordinate different agents.

## Concepts Learned

- LangGraph fundamentals
- Nodes and edges
- Shared state using TypedDict
- Conditional edges
- LLM-based intent classification
- Multi-agent orchestration
- Workflow vs Agent
- ReAct and Plan-and-Execute concepts

## Practical Implementation

Built a bakery assistant using LangGraph with three task-specific agents:

1. **Order Agent:** Handles customer order-related requests.
2. **FAQ Agent:** Handles bakery-related questions.
3. **General Agent:** Responds to greetings and general messages.

An LLM-based router classifies the customer's intent and directs the request to the appropriate agent using conditional edges.

## Technologies Used

- Python
- Google Colab
- Groq API
- LangChain
- LangGraph
- TypedDict

## Testing

Tested the routing system using:
- Cake order requests
- Bakery FAQ questions
- General greetings
- Additional order-related queries

## Learning Outcomes

- Understand how LangGraph structures agent workflows.
- Create nodes and connect them using edges.
- Share information through graph state.
- Implement conditional routing.
- Coordinate multiple task-specific agents.

## How to Run

1. Open the notebook in Google Colab.
2. Add `GROQ_API_KEY` to Colab Secrets.
3. Install the required packages.
4. Execute the notebook cells in order.
5. Run the test messages to observe agent routing.

**Course:** DriveReady OPC 2026  
**Day:** 6 – LangGraph and Multi-Agent Orchestration