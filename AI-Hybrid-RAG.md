Welcome to the rag wiki!
***


More too come 

> > > > > > > > > > > > > > > **W I P !!!!!!!!!!!!!**

Feature Overview: Intelligent Q&A with Traceability This interface allows users to query their uploaded database using natural language. Unlike standard AI chats, this feature is grounded strictly in the user's data, providing factual answers rather than creative generation. Crucially, every response includes a citation linking back to the specific source file, ensuring transparency and allowing users to verify the information's origin instantly.

Key Capabilities:

    Database Interrogation: Direct querying of the user's ingested documents.

    Factual Accuracy: Answers are derived solely from the provided data.

    Source Traceability: Displays the filename of the source document for every answer.



Project: Personal Knowledge Base RAG System
A secure, locally-hosted Retrieval-Augmented Generation (RAG) system designed for transparent document analysis and factual Q&A.
1. Overview
This project is a standalone Python application that allows users to ingest personal documents (PDF, DOCX, TXT), convert them into a searchable vector database, and query them using natural language.
Unlike "black box" AI tools, this system is built for transparency and control. It runs the database locally using Docker, ensuring that your long-term memory storage remains on your own infrastructure. It leverages Google's state-of-the-art Gemini models for processing, acting as a bridge between your private data and advanced AI reasoning.
2. The Tech Stack
This application is built on a modern, robust Python architecture designed for performance and maintainability.




Core Components
•	Language: Python 3.x
•	User Interface: [Streamlit](https://streamlit.io/) – chosen for its speed in building data-centric web interfaces.
•	Orchestration: [LangChain](https://www.langchain.com/) – utilized specifically for advanced text splitting and processing workflows.
•	Containerization: Docker & Docker Compose – ensures consistent deployment of the database services.

The Database Engine
•	Database: PostgreSQL
•	Vector Extension: pgvector – Allows the storage of document metadata and high-dimensional vector embeddings within the same SQL environment.
•	Driver: psycopg – Handles the connection between the Python application and the Postgres instance.


AI & Machine Learning Models
•	Generative Model (The Brain): gemini-2.5-flash
o	Why: Selected for its balance of high speed, low latency, and reasoning capabilities, making it ideal for real-time Q&A.
•	Embedding Model: models/text-embedding-004
o	Function: Converts text chunks into numerical vectors for semantic similarity searching.
________________________________________
3. Architecture & Data Flow
The system operates in a strict three-stage pipeline to ensure data integrity and traceability.




Phase 1: Ingestion & Processing
•	Input: The system accepts raw files via the Streamlit UI.
•	Extraction Libraries:
o	PDF: PyMuPDF (aka fitz) – High-speed text extraction.
o	DOCX: python-docx – Paragraph-level extraction.
o	TXT: Standard Python I/O.
•	Chunking Strategy:
o	The raw text is processed using LangChain's RecursiveCharacterTextSplitter.
o	Logic: It attempts to split text intelligently by separators (paragraphs \n\n, lines \n, spaces) to preserve semantic meaning.
o	Configuration: Chunk Size: 800 | Overlap: 80. This ensures that context is not lost at the "edges" of cut text.


Phase 2: Vectorization & Storage
1.	Cleaned text chunks are sent to the Embedding Model (text-embedding-004).
2.	The model returns a high-dimensional vector representation of the text.
3.	The text content, metadata (source filename), and vector are injected into the local PostgreSQL database.
Phase 3: Retrieval & Generation (RAG)
1.	User Query: The user asks a question in the UI.
2.	Semantic Search: The question is converted into a vector and compared against the database using Cosine Similarity.
3.	Context Retrieval: The top matching chunks are retrieved.
4.	Answer Generation: The LLM (gemini-2.5-flash) receives the user's question and the retrieved chunks. It is instructed to answer only based on that data.
5.	Traceability: The UI displays the answer along with the specific Source File Name for verification.
________________________________________
4. Hardware & Requirements
Because the heavy lifting of inference is handled via API, the local hardware requirements are modest. The system is optimized to run efficiently on standard workstations.
•	Reference System: Dell OptiPlex 9020 (SFF)
•	CPU: Modern Multi-core Processor (Intel Core i5/i7 recommended for smoother file processing).
•	RAM: 8GB - 16GB (File processing and Docker containers are the primary memory consumers).
•	Network: Stable internet connection required for API calls to Google Gemini.
________________________________________
5. Setup & Installation
(Prerequisites: Python 3.10+, Docker Desktop)
1.	Clone the Repository:
Bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2.	Environment Configuration:
Create a .env file in the root directory:
Code snippet
GOOGLE_API_KEY=your_google_api_key_here
POSTGRES_DB=vector_db
POSTGRES_USER=admin
POSTGRES_PASSWORD=secret
3.	Launch Database:
Bash
docker-compose up -d
4.	Install Dependencies:
Bash
pip install -r requirements.txt
5.	Run the Application:
Bash
streamlit run app.py
________________________________________
6. Transparency Note
This project was created to demonstrate a privacy-first approach to AI. By decoupling the storage (local SQL) from the intelligence (API), users maintain ownership of their knowledge base structure. No document text is permanently stored on external servers—data is only transmitted transiently for embedding and answer generation.