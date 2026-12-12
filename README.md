# supermarket_agent

An AI-powered supermarket customer support assistant built using Python, Retrieval-Augmented Generation (RAG), Model Context Protocol (MCP), LangChain, Ollama, and FastMCP.

## Student Information

- **Name:** Ubaid Ur Rehman Arshad
- **Roll Number:** Not Assigned
- **Class:** HCCDA-AI – Evening Class Batch 2

## Project Overview

Campus Mart Assistant helps customers get accurate answers to supermarket-related questions.

It uses two tools:

- **RAG:** Retrieves relevant information from the store policy document.
- **MCP:** Checks product availability, quantity, size, and prices through a FastMCP server.

The AI agent selects the appropriate tool based on the customer's question and avoids making up answers when information is unavailable.

## Technologies Used

- Python
- LangChain
- LangGraph
- Ollama
- Qwen 3.5 (4B)
- Nomic Embed Text
- FastMCP
- InMemoryVectorStore
- NumPy
- Retrieval-Augmented Generation (RAG)
- Model Context Protocol (MCP)

## Project Structure

```text
supermarket_agent/
│
├── data/
│   └── store_policy.txt
│
├── screenshots/
│   ├── 01_fastmcp.png
│   ├── 02_question1.png
│   ├── 03_question2.png
│   ├── 04_question3.png
│   ├── 05_question4.png
│   └── 06_question5.png
│
├── agent.py
├── stock_server.py
├── README.md
└── .gitignore
```

## Main Features

### 1. RAG – Store Policy Search

- Reads the store policy document.
- Splits the document into 300-character chunks with 50-character overlap.
- Generates embeddings using Nomic Embed Text.
- Stores document embeddings in an InMemoryVectorStore.
- Retrieves the three most relevant chunks for customer queries.

### 2. MCP – Stock Management

- Implements a FastMCP server.
- Provides the `check_stock` tool.
- Checks product availability and quantity.
- Returns product size and price in PKR.
- Handles unknown product queries.

### 3. AI Customer Support Agent

- Uses Qwen 3.5 (4B) through Ollama.
- Selects tools based on customer questions.
- Uses RAG for store policies and MCP for stock information.
- Can use both tools for questions involving multiple topics.
- Avoids guessing when information is unavailable.

## Test Results

The agent was tested with the following five questions:

| # | Test Question | Tool Used | Result |
|---|---|---|---|
| 1 | Can I return an opened packet of biscuits? | search_policy | Passed |
| 2 | Is rice in stock, and what is its price? | check_stock | Passed |
| 3 | My order is Rs. 2,500. Is home delivery free? | search_policy | Passed |
| 4 | Is milk available, and can I pay with JazzCash? | Both tools | Passed |
| 5 | Who is the owner of Campus Mart? | No tool | Passed |

**Overall Result: 5/5 Tests Passed**

### Sample Answers

1. Opened food items, including biscuits, cannot be returned at Campus Mart.
2. Rice is currently out of stock. Its price is Rs. 1,650 for 5 kg.
3. No, orders below Rs. 3,000 pay a delivery fee of Rs. 150.
4. Yes, 1 litre milk is available at Rs. 280. JazzCash is accepted.
5. I don't know. Please ask at the customer counter.

## Installation and Setup

### Prerequisites

- Python
- Ollama
- Required Ollama models

### 1. Install Dependencies

Run the following command in the project directory:

```bash
pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama numpy
```

### 2. Download Ollama Models

```bash
ollama pull qwen3.5:4b
ollama pull nomic-embed-text
```

Make sure Ollama is running before starting the agent.

### 3. Run the Project

From the `supermarket_agent` directory:

```bash
python agent.py
```

The agent will connect to the stock MCP server, retrieve policy information when needed, and execute all five test questions.

## Screenshots

The `screenshots/` directory contains evidence of:

- FastMCP server execution.
- All five test questions.
- Tools used for each question.
- AI-generated answers.

## Security

- No API keys, passwords, or sensitive credentials should be committed.
- The `.env` file is excluded through `.gitignore`.
- Virtual environment and Python cache files are excluded from version control.
- The original `data/store_policy.txt` file is kept unchanged.
