# UAT Plan - User Acceptance Testing

## Overview
Structured UAT with 8 researchers to evaluate BookIQ's AI query fidelity, authentication UX, and dataset coverage.

**Target Participants:** 5 academics + 3 independent scholars  
**Timeline:** 2 weeks after V3 deployment

---

## Test Objectives
1. Evaluate AI answer specificity and relevance
2. Test authentication flow (register, login, logout)
3. Assess dataset coverage for research-level queries
4. Collect feedback on UI/UX

---

## UAT Survey Questions

### Section 1: AI Query Quality
1. Ask BookIQ: "Recommend a book about machine learning for beginners" — Rate the answer (1-5)
2. Ask BookIQ: "What is the highest rated mystery book?" — Was the answer accurate? (Yes/No)
3. Ask BookIQ: "Summarize the themes of Frankenstein" — Rate relevance (1-5)

### Section 2: Authentication
4. Register a new account — Rate the process (1-5)
5. Login and logout — Any issues? (Yes/No)

### Section 3: Dataset Coverage
6. Search for a book in your research area — Was it found? (Yes/No)
7. Overall dataset quality rating (1-5)

### Section 4: Overall
8. Overall BookIQ rating (1-5)
9. What would you improve? (Open text)

---

## Feedback Triage Labels
| Label | Description |
|-------|-------------|
| `v3-auth` | Authentication issues |
| `v3-rag-accuracy` | AI answer quality issues |
| `v3-dataset` | Missing books/coverage |
| `v3-ux` | UI/UX improvements |

---

## Success Criteria
- Average AI rating ≥ 3.5/5
- Authentication success rate ≥ 90%
- Dataset coverage ≥ 70% for research queries

---

## V3 Roadmap (Post-UAT)
1. Fix top 5 issues from UAT feedback
2. Expand dataset to 1000+ books
3. Improve RAG accuracy with better chunking
4. Add email verification
5. Role-based access control (user/admin)