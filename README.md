# AI Barista Agent

A customer-facing AI recommendation agent built using Google ADK, Gemini, Firestore Vector Search, Streamlit, and Google Cloud Run.

## Live Demo

[View the deployed application](https://coffee-barista-a53szzh65q-el.a.run.app/)

![AI Barista Agent Demo](assets/ai-barista-demo.png)

## Overview

The AI Barista Agent provides personalized coffee recommendations using Retrieval-Augmented Generation (RAG). It retrieves relevant menu items from Firestore using vector similarity search and passes the retrieved data to Gemini to generate responses grounded in the current menu.

## Features

* Conversational recommendations powered by Gemini
* Semantic retrieval using Firestore Vector Search
* Grounded responses based on live menu data
* Dietary and allergen-aware recommendations
* Dynamic menu updates without redeployment
* Streamlit interface deployed on Google Cloud Run

## Technology Stack

* Python
* Google Gemini / Vertex AI
* Google Agent Development Kit (ADK)
* Cloud Firestore
* Firestore Vector Search
* text-embedding-005
* Streamlit
* Google Cloud Run

## Architecture

```text
User Query
    ↓
Query Embedding
    ↓
Firestore Vector Search
    ↓
Relevant Menu Items
    ↓
Google ADK Agent
    ↓
Gemini
    ↓
Grounded Response
```

## How It Works

1. Menu items are stored in Firestore with vector embeddings.
2. The user's query is converted into an embedding.
3. Firestore Vector Search retrieves the most relevant menu items.
4. Gemini generates a response using the retrieved menu data.

This allows new products to be added directly to Firestore and become available to the application without rebuilding or redeploying it.

## Project Structure

```text
coffee-barista-agent/
├── agent.py
├── app.py
├── menu.json
├── requirements.txt
├── seed.py
└── README.md
```

* `agent.py`: ADK agent and Firestore retrieval logic
* `app.py`: Streamlit interface
* `menu.json`: Initial menu dataset
* `seed.py`: Generates embeddings and seeds Firestore
* `requirements.txt`: Project dependencies

## Note

The live demo is hosted on Google Cloud Run and may become unavailable if the associated Google Cloud resources are disabled.
