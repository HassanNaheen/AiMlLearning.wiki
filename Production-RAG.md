An enterprise RAG operates via a two-part lifecycle: an Offline Data Pipeline (Ingestion, Chunking, Embedding, Indexing) and an Online Query Pipeline (Retrieval, Reranking, Generation)

RAG
Ingestion: Extracts raw data from diverse data sources (PDFs, internal wikis, SQL databases, APIs) and normalizes it into clean text

Ingestion──> Chunking ──> Embedding ──> Indexing ──> [Vector DB]