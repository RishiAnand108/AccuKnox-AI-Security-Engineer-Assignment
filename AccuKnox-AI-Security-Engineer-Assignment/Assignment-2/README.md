# Assignment 2 – AI, ML, Deep Learning and LLMs

Assignment 2 – AI, ML, deep learning and LLMs

## 1. Self-assessment

The following is a conservative starting point based on the candidate's described project work. The candidate must adjust each rating to match what they can implement independently and defend in a live interview.

Rating definitions from the employer: A means able to code independently; B means able to code under supervision; C means little or no understanding. These ratings should reflect practical ability, not familiarity with terminology.

## 2. High-level architecture of an LLM-based chatbot

A typical LLM chatbot can be organized into the following components:

Client interface: accepts user messages, displays model responses and manages the interaction experience.

Backend/API layer: exposes authenticated endpoints, validates requests, applies rate limits and coordinates the chatbot workflow.

Identity and access management: authenticates users and determines which conversations, documents and tools each user may access.

Conversation/context manager: maintains relevant conversation history, constructs prompts and controls the amount of context sent to the model.

LLM inference layer: calls a hosted model API or a self-hosted model and handles timeouts, retries and provider errors.

Knowledge retrieval (optional RAG): retrieves relevant passages from approved documents and supplies them as context to the model.

Tools/integrations (optional): allow the model to request approved actions through narrowly scoped functions. The backend, not the model, must authorize and execute sensitive actions.

Persistence and observability: stores conversation metadata and permitted audit events; records latency, errors, token usage and security signals.

Safety/security layer: checks input and output, protects secrets and personal data, enforces tool permissions, and monitors suspicious behavior.

For a RAG chatbot, the ingestion path typically extracts documents, splits them into chunks, creates embeddings and stores vectors with metadata. At query time, the system embeds the user query, retrieves relevant chunks, applies access-control filters, and passes the permitted context to the LLM. The model then generates an answer grounded in the retrieved material.

Security is not achieved by a system prompt alone. Retrieved documents and user inputs are untrusted data; the application must enforce authorization, validate tool arguments, restrict network and filesystem access, redact sensitive information where appropriate, and log security-relevant events.

## 3. Vector databases and a selection example

A vector database stores numerical embeddings and supports similarity search. An embedding model maps text, images or other content into a vector space where semantically related items are often located near one another. For example, 'reset my password' and 'I cannot access my account' may use different words but have similar semantic representations.

A common retrieval workflow is: (1) collect documents, (2) split them into chunks, (3) generate embeddings, (4) store vectors with source metadata, (5) embed the user's query, (6) retrieve the nearest permitted vectors, and (7) pass relevant text to the LLM as context.

Important concepts include cosine similarity, dot product, Euclidean distance, approximate nearest-neighbour indexing, HNSW, metadata filtering, hybrid keyword/vector search, chunk size and overlap, and embedding-model choice.

Hypothetical use case: an internal enterprise knowledge assistant that answers questions from engineering manuals, security policies and incident-response documents. I would evaluate Qdrant as a candidate because it is designed for vector search, supports metadata filtering and can be self-hosted. Self-hosting may help an organization control where its data is processed, although it does not by itself guarantee security or compliance.

I would compare Qdrant with pgvector and managed services such as Pinecone. If the application already relies heavily on PostgreSQL and needs moderate-scale vector search alongside relational records, pgvector may reduce operational complexity. A managed vector service may be attractive when the team prioritizes managed operations and elastic scaling. The final choice should be based on measured retrieval quality and latency, expected data volume, filtering requirements, access-control design, deployment constraints, backup/restore, operational expertise and cost.

A critical security point for this role: vector similarity is not authorization. The retrieval layer must filter by tenant, user permissions and document ACLs before returning context. Otherwise, a chatbot can leak information from documents the requesting user should not see.
