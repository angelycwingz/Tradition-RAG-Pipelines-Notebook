# README for pdf_loader.ipynb

## Overview
The `pdf_loader.ipynb` notebook provides a comprehensive step-by-step guide to implementing a traditional Retrieval-Augmented Generation (RAG) pipeline. This notebook demonstrates the process of ingesting data, embedding it, storing it in a vector database, and retrieving relevant information based on user queries.

## Key Steps in the Notebook

1. **Data Ingestion**:
   - The notebook begins by processing all PDF files in a specified directory.
   - It uses `PyPDFLoader` to load the content of each PDF and adds metadata such as the source file and file type.

2. **Text Splitting**:
   - The loaded documents are split into smaller chunks using the `RecursiveCharacterTextSplitter`.
   - This step ensures better performance during the retrieval process by creating manageable text chunks.

3. **Embedding Generation**:
   - The `EmbeddingManager` class is introduced to generate embeddings for the text chunks using the `SentenceTransformer` model.
   - These embeddings represent the semantic meaning of the text.

4. **Vector Store Management**:
   - The `VectorStore` class is used to manage the document embeddings in a persistent ChromaDB vector store.
   - Documents and their embeddings are added to the vector store for efficient retrieval.

5. **Retriever Pipeline**:
   - The `RAGRetriever` class is implemented to handle query-based retrieval from the vector store.
   - It generates embeddings for user queries and retrieves the most relevant documents based on similarity scores.

6. **Example Queries**:
   - The notebook concludes with example queries to demonstrate the retrieval process, showcasing how the pipeline can be used to extract relevant information from the ingested documents.

## Purpose
This notebook serves as a practical example for building a traditional RAG pipeline. It is useful for anyone looking to understand the core components of RAG and how to implement them using Python libraries such as `langchain`, `sentence-transformers`, and `chromadb`.