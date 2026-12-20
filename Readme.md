# LangGraph + Groq CLI Chatbot

A lightweight, conversational command-line chatbot built with **LangGraph** and **Groq** (`openai/gpt-oss-20b`). It uses a structured Pydantic state and in-memory checkpointing to maintain conversation context across turns.

## Features

- **Stateful Graph Architecture**: Built using LangGraph's `StateGraph` (`START -> Chatbot -> END`).
- **Conversation Memory**: Uses `InMemorySaver` and a `thread_id` to remember previous messages within a session.
- **Fast Inference**: Powered by `ChatGroq` running the `openai/gpt-oss-20b` model.
- **Structured State**: Validates and appends message history using Pydantic and `add_messages`.

## Prerequisites

- Python 3.9+
- A [Groq API Key](https://console.groq.com/)

## Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>

## Install dependencies:
pip install langgraph langchain-groq pydantic python-dotenv

## Set up environment variables:
GROQ_API_KEY=your_groq_api_key_here