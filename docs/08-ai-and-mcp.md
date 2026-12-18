# AI, LLM and MCP: Basic to Medium

Interviews for 5-year engineers now often include AI questions. They focus on how you would integrate AI into a backend, not on training models.

## Checklist
- [ ] **LLM basics**: tokens, context window, temperature, top-p, system vs user prompts, hallucination
- [ ] **Prompting**: clear instructions, few-shot examples, structured (JSON) output, prompt injection risks
- [ ] **Embeddings and vector search**: what embeddings are, similarity search, vector DBs (pgvector, OpenSearch, Pinecone)
- [ ] **RAG**: chunking, embedding, retrieval, re-ranking, grounding answers with sources
- [ ] **Tool/function calling**: the model chooses a tool, your code executes it
- [ ] **Agents**: loop of reason, act, observe; limits and guardrails
- [ ] **Evaluation and safety**: test sets, cost and latency monitoring, PII handling, rate limits, caching
- [ ] **Spring AI**: `ChatClient`, prompt templates, vector store, tool calling
- [ ] **AWS Bedrock** basics for hosting model access
- [ ] **MCP (Model Context Protocol)**: see below

## MCP in simple terms
MCP is an open protocol that lets AI applications connect to external tools and data in a standard way, like a USB-C port for AI.

- **Host**: the AI app (for example Claude Desktop or an IDE).
- **Client**: lives inside the host and keeps a 1:1 connection to a server.
- **Server**: exposes capabilities. A server can offer:
  - **Tools**: actions the model can call (for example `create_ticket`).
  - **Resources**: read-only data (files, DB rows).
  - **Prompts**: reusable prompt templates.
- **Transports**: `stdio` (local process) and Streamable HTTP (remote servers).
- Messages use JSON-RPC 2.0.
- Spec and docs: https://modelcontextprotocol.io

## Common interview questions
1. What is an LLM and what are tokens and a context window?
2. What does temperature do?
3. What causes hallucinations and how do you reduce them?
4. Explain RAG. Why use it instead of fine-tuning?
5. How do you chunk documents and why does chunk size matter?
6. What are embeddings and how does vector search work?
7. What is function/tool calling? Walk through the flow.
8. What is MCP and what problem does it solve? How is it different from a plain REST API or function calling?
9. What are MCP tools vs resources vs prompts?
10. stdio vs HTTP transport: when to use which?
11. How would you expose your Spring Boot service as an MCP server? How do you secure it (auth, least privilege, human approval for risky tools)?
12. What is prompt injection and how do you defend against it?
13. How do you keep cost and latency under control (caching, smaller models, streaming, token limits)?
14. How do you evaluate the quality of an AI feature?
15. How would you add a "chat with our docs" feature to an existing application?

## Hands-on
- Call an LLM API from Spring Boot (Spring AI) and return structured JSON.
- Build a small RAG service: Postgres + pgvector, ingest 10 docs, answer questions with citations.
- Build an MCP server with one tool (for example `get_order_status`) using the Java MCP SDK or Spring AI MCP server starter, and connect it to an MCP client.
