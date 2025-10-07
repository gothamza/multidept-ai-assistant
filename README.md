# 🤖 Obystech AI Platform (Showcase)

This repository presents the results and product overview of a private, full‑stack AI platform delivered at Obystech. It includes a mobile‑responsive Next.js front‑end, a FastAPI/LangChain back‑end, Retrieval‑Augmented Generation (RAG), chat management, and secure document/folder workspaces.

## 📊 Architecture Diagram
![Legacy Architecture Diagram](./architecture-diagram-legacy.png)
*Legacy architecture (before Next.js frontend implementation)*

## 📄 Documentation
[View Front‑End PDF Walkthrough](./MultiDept%20AI%20Assistant%20.pdf)

## 🎯 Overview
- Full‑stack AI system for team knowledge and conversational search
- Multi‑chat with RAG per chat, collection context, and message streaming
- Document/folder management with team workspaces and public/private access
- Production‑grade APIs, observability, and VPS deployment

## ✨ Key Features

### 🎨 Front‑End (Next.js, mobile‑responsive)
- Chat workspace
  - Multiple chats, per‑chat RAG toggle, collection/document selection
  - Streaming responses, copy/share actions, markdown rendering
- History & Listings
  - Cursor‑based pagination for chat history and documents
  - Filters/sorting, optimistic UI updates for large datasets
- Access & UX
  - Team workspaces, guarded routes, granular permissions (public/team/private)
  - Tailwind CSS + component library; responsive/mobile‑first layout

### ⚙️ Back‑End (FastAPI · LangChain/LangGraph · MCP)
- LLM APIs
  - Chat, RAG, and image generation endpoints with typed schemas and validation
  - OAuth2/JWT authentication; role‑based access to users/collections
- RAG Pipeline
  - Ingestion (PDF/URL), chunking, HF embeddings
  - Hybrid/vector search with MMR re‑ranking; per‑chat memory scoped by collection
- Agents/Tools
  - LangGraph workflows; MCP integration to safely call external tools/services
  - Structured logging, rate limiting, idempotency; paginated history endpoints

### 🔒 Data & Access Control
- Two databases (Dockerized): PostgreSQL + ChromaDB (vector store)
- Visibility model: public, team, private; enforced at query time and in services
- Audit‑friendly service layer and consistent response contracts

### 🚀 Deployment
- Docker Compose multi‑service stack (API, Front‑End, Databases, MCP service)
- VPS deployment with reverse proxy + SSL, healthchecks, zero‑downtime restarts
- Environment parity (dev/prod), persistent volumes, env‑based secrets

## 🛠️ Tech Stack
- Front‑End: Next.js (React), Tailwind CSS
- Back‑End: FastAPI, LangChain/LangGraph, MCP
- Databases: PostgreSQL, ChromaDB (vector)
- Infra: Docker, Docker Compose, VPS (reverse proxy/SSL)
- Extras: Hugging Face (image generation), Sonner/Toasts, React Query

## 🎬 Screens & Demo
- Full UI walkthrough: [PDF](./MultiDept%20AI%20Assistant%20.pdf)
- Suggested additions (optional): GIFs or screenshots in a `screens/` folder

## 📝 Notes
- This repository shares outcomes and product design only; application code is private.
- For collaboration or a live demo, please reach out.

## 📧 Contact
**Hamza Bouktitiya**  
💼 LinkedIn: [linkedin.com/in/hamza-bouktitiya-604471253](https://linkedin.com/in/hamza-bouktitiya-604471253)  
✉️ Email: bouktitiya.hamza.post@gmail.com

