# System Architecture & Technical Deep Dive

**Version:** 1.0 (Stable)  
**Architect:** The Human Architect  
**Implementation:** Hybrid RAG / Python / Docker

---

## 1. Executive Summary
This project represents a **Hybrid RAG (Retrieval-Augmented Generation)** system designed to bridge the gap between static personal data and dynamic AI reasoning. Unlike standard "chatbots," this system creates a persistent, searchable memory layer that allows Large Language Models (LLMs) to answer questions based on specific, private datasets with high accuracy.

The core philosophy is **"No-Code Accessibility."** While the backend is sophisticated, the frontend (Streamlit) is designed for users to manage data, swap AI models, and configure profiles without writing a single line of Python.

---

## 2. The Core Stack

The system allows for a "containerized" deployment, ensuring that the complex dependencies required for vector mathematics run identically on any machine.

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Frontend/UI** | Streamlit | The control center. Handles user interaction, profile management, and chat visualization. |
| **Orchestrator** | Docker Desktop | Encapsulates the environment. Manages the database service and ensures cross-platform compatibility. |
| **Database** | PostgreSQL 16+ | The persistent storage layer for relational data (users, logs, file paths). |
| **Vector Engine** | pgvector | The AI extension for Postgres. Enables high-dimensional vector storage and cosine similarity search. |
| **Logic Layer** | Python | Handles the embedding pipeline, RAG retrieval logic, and LLM communication. |

---

## 3. The "Hybrid" RAG Logic
Why call it "Hybrid"? Pure vector search is often fuzzy. Pure keyword search misses context. This architecture uses **PostgreSQL** to combine both.

### The Workflow
1.  **Ingestion:** User uploads a document or URL.
2.  **Chunking:** The system breaks text into manageable pieces.
3.  **Embedding:** An Embedding Model converts text into vectors (arrays of floating-point numbers).
4.  **Storage:** Vectors are stored in `pgvector` columns alongside standard SQL metadata (Source, Date, Author).
5.  **Retrieval (The Hybrid Step):**
    * *Semantic Search:* Finds concepts that match the "meaning" of the query.
    * *Metadata Filtering:* Restricts answers to specific sources or user profiles using standard SQL `WHERE` clauses.

---

## 4. Key Features & Modules

### A. The Database (Postgres + pgvector)
We chose PostgreSQL over simple vector stores (like Chroma or FAISS) for **Persistence** and **Scalability**.
* **Data Safety:** ACID compliance means data isn't lost if the app crashes.
* **Complex Queries:** We can ask questions like *"Find the most relevant paragraphs about 'Budgets' (Vector) but only from documents uploaded in 'December' (SQL)."*
* **Deployment:** Docker Desktop handles the `pgvector` compilation automatically, removing the need for local C++ build tools.

### B. Dynamic AI Host Switching
* **Goal:** Model Agnosticism.
* **Function:** Through the Streamlit UI, users can hot-swap the "Brain" of the operation.
    * *Local Privacy:* Switch to a local model (e.g., Ollama/Llama 3) for sensitive data.
    * *Cloud Power:* Switch to cloud APIs (e.g., Gemini, OpenAI) for complex reasoning tasks.
* **Mechanism:** The logic layer abstracts the API calls, so the rest of the system doesn't care which brain is being used.

### C. User Profiles & Loadouts (Coming Soon)
* **Concept:** Context switching.
* **Usage:** A user can select a "Coding Profile" which only loads documentation vectors, or a "Creative Writing Profile" which loads narrative vectors. This prevents the AI from getting confused by irrelevant data.

### D. URL & Source Management
* **No-Code Entry:** Users can manage their knowledge base via the UI. Adding a URL triggers a scraper that automatically fetches, cleans, embeds, and indexes the content into the database.

---

## 5. Why Docker?
New users often ask, *"Why can't I just run the script?"*

The inclusion of **Docker Desktop** is a strategic architectural choice:
1.  **Dependency Hell:** `pgvector` requires specific libraries to perform vector math. Installing these manually on Windows is painful. Docker delivers a pre-packaged "Linux" environment where these just work.
2.  **Isolation:** The database runs in its own sandbox. It will not interfere with other databases installed on your local machine.
3.  **Reset Capability:** If the database gets corrupted during experimentation, you can simply destroy the container and respawn it in seconds.

---

## 6. Future Roadmap
* **Multi-Agent Orchestration:** Allowing the system to assign different sub-tasks to different AI models.
* **Visual Knowledge Graph:** Utilizing SQL relationships to visually map how documents connect to one another.