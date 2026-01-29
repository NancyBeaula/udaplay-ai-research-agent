# 🎮 UdaPlay – AI Game Research Agent

UdaPlay is an AI-powered research assistant designed to answer natural language questions about video games using a hybrid **Retrieval-Augmented Generation (RAG)** and **web search fallback** architecture.

This project demonstrates the design of a **production-style AI agent** that reasons over internal knowledge first and intelligently decides when external information is required.

---

## 🚀 Key Capabilities

- Semantic search over a local video game dataset using **ChromaDB**
- Retrieval-Augmented Generation (RAG) with OpenAI embeddings
- Intelligent fallback to **web search (Tavily API)** when internal knowledge is insufficient
- LLM-based evaluation layer to assess retrieval quality
- Stateful agent workflow with confidence scoring
- Clean, structured responses with citations

---

## 🧠 Architecture Overview

### Part 1 – Offline RAG Pipeline
- Process and embed structured video game data from JSON files
- Store embeddings in a persistent **ChromaDB** vector database
- Enable semantic search over game metadata

### Part 2 – AI Research Agent
The agent follows a **state-machine workflow**:

1. **Retrieve** – Search the local vector database  
2. **Evaluate** – Judge whether retrieved data is sufficient  
3. **Web Search (Fallback)** – Query Tavily if confidence is low  
4. **Answer** – Generate a structured, cited response  

---

## 🛠️ Tools Implemented

- `retrieve_game` – Semantic search over the ChromaDB vector database  
- `evaluate_retrieval` – LLM-based evaluation of retrieval usefulness  
- `game_web_search` – Web search fallback using Tavily API  

---

## 📁 Project Files

- `Udaplay_01_solution_project.ipynb`  
  → Offline RAG pipeline and vector database creation  

- `Udaplay_02_solution_project.ipynb`  
  → Stateful AI agent with tools, evaluation logic, and execution  

---

## 🔐 Environment Setup

API keys are loaded securely via environment variables.


## 🧪 Example Questions

When was Pokémon Gold and Silver released?

Which was the first 3D Mario platformer?

Was Mortal Kombat X released for PlayStation 5?

## 📊 Results

The UdaPlay agent successfully demonstrated:

Accurate answers using internal RAG only when data was available

Correct detection of insufficient internal knowledge

Automatic fallback to web search with reliable citations

High confidence scores (≈0.9) for verified answers

## ➡️ Sample Outcomes

Pokémon Gold & Silver → answered via local vector DB

Super Mario 64 → answered via local vector DB

Mortal Kombat X (PS5) → required web fallback and citation

This confirms the agent’s ability to reason, evaluate, and adapt dynamically.
