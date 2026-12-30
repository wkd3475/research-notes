---
title: 'Building Agent Systems on AWS — Features & Open Source by Layer'
---

> Source: [Amazon Bedrock AgentCore Documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)

---

## Why I looked this up

- **Trigger:** I want to understand how to build an agent system on AWS and which open-source project corresponds to each piece.
- **Context:** Studying Amazon Bedrock AgentCore / Bedrock Agents and mapping managed AWS services to open-source equivalents layer by layer.
- **Questions I had:** What are the layers of an agent system? What features does each layer provide? Where do standards like MCP, A2A, OpenTelemetry GenAI, x402, and Cedar fit?

---

## What stood out

- **Memorable parts:** AgentCore is modular — Harness, Runtime, Memory, Gateway, Identity, Code Interpreter, Browser, Observability, Payments, Evaluations, Optimization, Policy, and Registry — and each service works on its own with any framework or model.
- **Parts I questioned:** How much of each layer should be managed vs. built? Where is the boundary between the tool gateway and the orchestrator?
- **Connections to my experience:** Most OSS stacks assemble separate projects; AWS bundles the same responsibilities into one managed platform.

---

## What I learned

### Layer map: AWS ↔ open source

| Layer | AWS | Open source | Key features |
|-------|-----|-------------|--------------|
| L1 Orchestration | Bedrock Agents, AgentCore Harness/Runtime, Strands Agents SDK | LangGraph, CrewAI, AutoGen, Agno, LlamaIndex, OpenAI Agents SDK, Pydantic AI, Google ADK, Mastra | graphs/workflows, multi-agent, durable execution, HITL, state/checkpoints |
| L2 Model serving / gateway | Bedrock, SageMaker | vLLM, SGLang, TGI, Ollama, llama.cpp, LiteLLM, Portkey Gateway, Kong AI Gateway | multi-provider, OpenAI-compatible API, routing/fallback, caching, spend tracking |
| L3 Tools / MCP / gateway | AgentCore Gateway, action groups, Policy, Registry | MCP + servers, FastMCP, mcp-use, Smithery, Docker MCP Toolkit | MCP, OpenAPI→tool, schema validation, auth, policy enforcement |
| L4 Memory / state | AgentCore Memory, DynamoDB, ElastiCache, S3 | Mem0, Letta (MemGPT), Zep, LangGraph checkpointer/store, Redis, Qdrant, Chroma, pgvector | short vs long-term, semantic recall, scopes, graph memory |
| L5 RAG / knowledge base | Bedrock Knowledge Bases, OpenSearch, Aurora pgvector, S3 Vectors | LlamaIndex, Haystack, RAGFlow, Unstructured, Docling, FAISS, LanceDB | ingestion, chunking, embeddings, hybrid search, reranking, citations |
| L6 Runtime / sandbox | AgentCore Runtime, Code Interpreter, Browser, Lambda, ECS/EKS | Firecracker, Kata Containers, gVisor, E2B, Daytona, OpenHands runtime, Playwright, Browser-use, Lightpanda | session isolation, shell/FS, cold start, code execution, browser automation |
| L7 Guardrails / policy | Bedrock Guardrails, AgentCore Policy (Cedar/Dogwood), IAM | NeMo Guardrails, Guardrails AI, Llama Guard, LlamaFirewall, Presidio, OPA, Cedar, Casbin | moderation, PII, prompt injection, allow/deny tool calls |
| L8 Observability / eval | AgentCore Observability, Evaluations, Optimization, CloudWatch, X-Ray | Langfuse, Arize Phoenix, LangSmith, OpenLLMetry, Helicone, W&B Weave, Ragas, DeepEval, promptfoo, Inspect AI | traces/spans, tokens/cost, LLM-as-judge, datasets, A/B, prompt optimization |
| L9 Identity / auth | AgentCore Identity (Cognito/Okta/Entra/Auth0), IAM | Keycloak, Authentik, Ory, SPIRE/SPIFFE, Vault, OPA | OAuth2/OIDC, token exchange, per-agent credentials, least privilege |
| L10 Durable workflow / events | Step Functions, EventBridge, SQS/SNS | Temporal, Hatchet, Prefect, Dagster, Airflow, Windmill, Inngest | durable execution, retries, scheduling, event-driven |
| L11 Payments | AgentCore Payments (x402, MPP) | x402 (Coinbase, open protocol) | microtransactions, wallets, spending limits, buyer approval |
| L12 Registry / discovery | AgentCore Registry | MCP Registry, Smithery, mcp.so, Docker MCP Catalog, Backstage | catalog, publish/review/approve, semantic + keyword search |

### Local build: same layers, local choices

When building the agent on your own machine first, each layer has a local stand-in; swap to AWS when moving to production.

| Layer | Local dev (on your machine) | AWS (production) |
|-------|-----------------------------|-------------------|
| L1 Orchestration | LangGraph, CrewAI, OpenAI Agents SDK, your coding-agent harness (omp, Claude Code) | Bedrock Agents, AgentCore Harness/Runtime |
| L2 Model serving | Ollama, llama.cpp, LM Studio, vLLM, LiteLLM proxy | Bedrock, SageMaker |
| L3 Tools / MCP | local MCP servers over stdio, FastMCP, shell/file tools | AgentCore Gateway |
| L4 Memory / state | files, SQLite, LangGraph SqliteSaver, local Redis, Chroma | AgentCore Memory, DynamoDB, ElastiCache |
| L5 RAG | local vector DB (Chroma, LanceDB, FAISS, sqlite-vec), local embeddings | Bedrock Knowledge Bases, OpenSearch, Aurora pgvector |
| L6 Runtime / sandbox | local process, Docker, bubblewrap/gVisor, macOS sandbox | AgentCore Runtime (microVM), Code Interpreter, Browser |
| L7 Guardrails | Presidio, NeMo Guardrails, regex rules, local OPA | Bedrock Guardrails, AgentCore Policy |
| L8 Observability | Langfuse/Phoenix via Docker, OTel collector, log files | AgentCore Observability, CloudWatch |
| L9 Identity | env vars, .env, OS keychain, 1Password CLI, SSH keys | AgentCore Identity, IAM |
| L10 Workflow | local scheduler/cron, Temporal dev server, Prefect local | Step Functions, EventBridge |
| L11 Payments | local mock, x402 dev client | AgentCore Payments |
| L12 Registry | local folders (skills/, mcp.json) | AgentCore Registry |

- **What carries over:** the framework, tool definitions (MCP), prompts, and eval sets.
- **What changes:** model endpoint (base URL → Bedrock), identity/secrets (env → IAM/AgentCore Identity), sandbox (process → microVM), observability (local → OTel/CloudWatch).

### Key takeaways

1. An agent system splits into clear layers — orchestration, model serving, tools, memory, retrieval, runtime, guardrails, observability, identity, workflows, payments, registry.
2. AWS AgentCore covers these as managed modular services; every layer has mature OSS counterparts, so a stack can be assembled per layer.
3. Protocols standardize the seams: MCP (tools), A2A (agent-to-agent), OpenTelemetry GenAI (observability), x402 (payments), Cedar/Dogwood (policy).

### Try next

- [ ] Deep dive on AgentCore Harness / Runtime isolation (microVM)
- [ ] Compare LangGraph vs CrewAI vs OpenAI Agents SDK for durable multi-agent flows
- [ ] Trace an agent end to end with OpenTelemetry + Langfuse

---

## Memo

Study date: 2026-12-30. Sources: AWS AgentCore docs, awesome-agent-infrastructure, Agent Stack Directory.
