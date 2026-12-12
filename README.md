# AI-Powered Document Intelligence System (RAG)
**IEEE LGU Student Branch — AI/ML Domain (Week 7 Assignment)**

## Project Overview
This project implements a Retrieval-Augmented Generation (RAG) assistant that loads PDF or TXT documents, converts them into semantic vector embeddings, stores them in a FAISS vector database, and uses a local Large Language Model (`flan-t5-base`) to answer user questions strictly based on the document's content.

## Technologies Used
* **Python & Google Colab:** Development environment
* **PyPDF:** PDF text extraction
* **Sentence Transformers (`all-MiniLM-L6-v2`):** Generating dense text embeddings
* **FAISS (`faiss-cpu`):** Vector database for fast similarity search
* **Hugging Face Transformers (`google/flan-t5-base`):** Local LLM for context-aware answer generation

## Implementation Workflow
1. **Document Loading:** Reads a `.pdf` or `.txt` file and extracts raw text.
2. **Chunking:** Splits the document into smaller, meaningful sections.
3. **Embedding Generation:** Converts each text chunk into numerical vectors using `all-MiniLM-L6-v2`.
4. **Vector Indexing:** Stores vectors in a FAISS `IndexFlatL2` database.
5. **Retrieval & Generation:** Encodes the user's question, retrieves the top-2 most relevant chunks from FAISS, and passes them as context to `flan-t5-base` to generate a grounded answer.

## How to Run
1. Open `rag_document_assistant.ipynb` in Google Colab.
2. Click **Runtime > Run all** to install dependencies, build the FAISS index, and run the 5 automated test questions.
3. Use the interactive prompt at the bottom to ask your own questions.

## Deliverables Included
* `rag_document_assistant.ipynb` — Complete working RAG notebook
* `AI_Concepts.md` — Written explanations of the 5 modern AI concepts
* `![RAG Output](image.png)` — Screenshots demonstrating the assistant answering questions

## Author
* **Muhammad Hammad Atif**
