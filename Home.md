# BookIQ - Project Wiki

## Overview
BookIQ is an AI-powered book intelligence platform built with Django REST Framework, React.js, ChromaDB, and Google Gemini.

**Live Demo:** https://book-intelligence-platform-production.up.railway.app

---

## MoSCoW Prioritization

### Must Have ✅
- Book scraping and database (588+ books)
- RAG-based Q&A using Gemini AI
- JWT Authentication (Register, Login, Logout)
- ChromaDB vector search
- REST API with 7 endpoints
- Railway deployment

### Should Have 🔄
- Dataset expansion to 1000+ books
- RAG accuracy improvements
- Protected routes on frontend
- Email verification

### Could Have 💡
- Password reset via email
- Role-based access control (user/admin)
- Confidence scores on AI answers
- Book recommendations UI improvement

### Won't Have (this version) ❌
- Social sharing
- Multi-language UI
- Mobile app
- Payment integration

---

## User Stories

| ID | As a... | I want to... | So that... |
|----|---------|--------------|------------|
| US-01 | User | Register an account | I can save my chat history |
| US-02 | User | Login with JWT | My session is secure |
| US-03 | User | Ask AI about books | I get intelligent recommendations |
| US-04 | User | Search books by genre | I find relevant books quickly |
| US-05 | Admin | View all users | I can manage the platform |

---

## Dataset Sourcing Pipeline

- books.toscrape.com   →   BeautifulSoup scraper   →   CSV
- Project Gutenberg (gutendex.com)   →   REST API   →   JSON
- Open Library   →    API   →   JSON

       ↓
- Deduplication (title + author match)

       ↓
- SQLite (structured data) + ChromaDB (embeddings)

---

## ChromaDB Configuration

- **Collection:** `books`
- **Embedding function:** Default (sentence-transformers)
- **Persist directory:** `./chroma_db`
- **n_results:** 5 (RAG retrieval)

---

## API Contract

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | /api/books/ | No | List all books |
| GET | /api/books/{id}/ | No | Book detail |
| GET | /api/books/{id}/recommend/ | No | Recommendations |
| POST | /api/ask/ | No | Ask AI question |
| GET | /api/history/ | No | Chat history |
| POST | /api/register/ | No | Register user |
| POST | /api/token/ | No | JWT login |
| POST | /api/token/refresh/ | No | Refresh token |