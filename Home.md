# Welcome to the AI Hybrid RAG Wiki

**Private Intelligence. Local Control.**

Welcome to the official documentation for **AI Hybrid RAG**. This wiki serves as the comprehensive knowledge base for developers, contributors, and power users who want to understand the inner workings of the "Private Knowledge Engine."

While the [README](https://github.com/srfujiautotec11-cell/rag/blob/main/README.md) covers quick installation, this Wiki covers the **"Why"** and the **"How."**

---

## 📚 Documentation Structure

### 🚀 Getting Started
* **[Installation Guide](Installation-Guide)**: Detailed breakdown of the setup process, including manual `pgvector` troubleshooting and Docker specifics.
* **[Configuration](Configuration)**: Deep dive into the `.env` settings, switching between Gemini (Hybrid) and Ollama (Local), and performance tuning.

### 🧠 Architecture & Design
* **[The Framework](Framework)**: Understanding the "Systems Thinking" behind the code. How the Document Processor, Vector Store, and LLM Service interact.
* **[Database Schema](Database-Schema)**: How we structure data in PostgreSQL and how vector embeddings are stored.

### 🛠️ Development & Roadmap
* **[Project Roadmap](Roadmap)**: Our "For-sight" into the future. Planned features (Multi-modal support, Offline mode) and known limitations.
* **[The Developer Journey](Journey)**: A log of the challenges faced (like the `pgvector` battle) and lessons learned during development.
* **[Publishing Guide](Publishing-Guide)**: Standards for contributing code, commit message styles ("Intent over Code"), and release protocols.

---

## ❓ FAQ & Troubleshooting

**Q: Why do I need Google API if it's "Private"?**
A: The *Hybrid* mode uses Google for the intelligence (LLM) but keeps your *Storage* local. If you need 100% privacy, switch to the **Local Mode** (Ollama) detailed in the Configuration page.

**Q: My database connection is failing.**
A: Ensure your Docker container is running or that you have manually installed the `pgvector` extension. See the [Installation Guide](Installation-Guide) for the "Hard Way" instructions.

---

*This Wiki is a living document. If you find gaps, please open an Issue.*

