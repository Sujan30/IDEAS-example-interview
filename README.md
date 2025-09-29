# IDEAS-example-interview
design a simple rest api

# Backend Interview Challenge — Coin Flip API

Welcome! Your task is to design and implement a **simple REST API** with 2–3 endpoints. The scenario: a service that flips a fair coin.

You may use **any language or framework** you prefer (Java/Spring Boot, Python/Flask/FastAPI, Node/Express, Go/Fiber, etc.). Keep it small, clean, and production-ish.

---

## 📋 Requirements

### Core Endpoints (required)
1. `POST /flip`  
   - Flips a fair coin once.  
   - **Response (200)**:
     ```json
     {
       "result": "heads"
     }
     ```

2. `POST /multiple-flips`  
   - Body contains `{ "count": <integer> }`.  
   - Flips a coin `count` times and returns tallies.  
   - **Request**:
     ```json
     { "count": 10 }
     ```
   - **Response (200)**:
     ```json
     {
       "count": 10,
       "heads": 6,
       "tails": 4
     }
     ```
   - **Validation**:
     - `count` must be an integer between **1 and 1_000**.
     - On invalid input, return **400** with a useful error payload.

### Optional Endpoint (nice-to-have)
3. `GET /health`  
   - Returns simple service health info:
     ```json
     { "status": "ok" }
     ```

---

## ✅ Functional Rules

- The coin should be **fair** (50/50) using a proper RNG.
- Responses must be **JSON**.
- Handle **errors**:
  - **400** for bad input.
  - **415** for wrong content type (if enforced).
  - **500** for unexpected server errors.

**Error example (400):**
```json
{
  "error": "Invalid count",
  "details": "count must be an integer between 1 and 1000"
}


