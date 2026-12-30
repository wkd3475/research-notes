---
title: 'AWS에서 Agent 시스템 구축 — 레이어별 기능과 오픈소스'
---

> 원문: [Amazon Bedrock AgentCore 문서](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)

---

## 왜 이 글을 찾아봤나

- **계기:** AWS 위에서 Agent 시스템을 어떻게 구축하는지, 각 기능에 대응하는 오픈소스가 무엇인지 이해하고 싶었다.
- **배경:** Amazon Bedrock AgentCore / Bedrock Agents를 공부하며 관리형 AWS 서비스와 레이어별 오픈소스 대안을 비교 중.
- **질문:** Agent 시스템의 레이어는 어떻게 나뉘나? 각 레이어는 어떤 기능을 지원하나? MCP·A2A·OpenTelemetry GenAI·x402·Cedar 같은 표준은 어디에 끼나?

---

## 읽으면서 느낀 점

- **기억에 남는 부분:** AgentCore는 Harness, Runtime, Memory, Gateway, Identity, Code Interpreter, Browser, Observability, Payments, Evaluations, Optimization, Policy, Registry로 모듈화돼 있고, 각 서비스를 어떤 프레임워크·모델과도 독립적으로 쓸 수 있다.
- **의문이 든 부분:** 각 레이어를 관리형으로 쓸지 직접 만들지? 툴 게이트웨이와 오케스트레이터의 경계는 어디인가?
- **내 경험과의 연결:** 오픈소스 스택은 보통 여러 프로젝트를 조합해서 만들지만, AWS는 같은 책임들을 하나의 관리형 플랫폼으로 묶어 제공한다.

---

## 배운 것

### 레이어별 매핑: AWS ↔ 오픈소스

| 레이어 | AWS | 오픈소스 | 핵심 기능 |
|--------|-----|----------|-----------|
| L1 오케스트레이션 | Bedrock Agents, AgentCore Harness/Runtime, Strands Agents SDK | LangGraph, CrewAI, AutoGen, Agno, LlamaIndex, OpenAI Agents SDK, Pydantic AI, Google ADK, Mastra | 그래프/워크플로우, 멀티에이전트, durable 실행, HITL, 상태/체크포인트 |
| L2 모델 서빙 / 게이트웨이 | Bedrock, SageMaker | vLLM, SGLang, TGI, Ollama, llama.cpp, LiteLLM, Portkey Gateway, Kong AI Gateway | 멀티 프로바이더, OpenAI 호환 API, 라우팅/폴백, 캐시, 지출 추적 |
| L3 툴 / MCP / 게이트웨이 | AgentCore Gateway, action groups, Policy, Registry | MCP + 서버, FastMCP, mcp-use, Smithery, Docker MCP Toolkit | MCP, OpenAPI→툴, 스키마 검증, 인증, 정책 집행 |
| L4 메모리 / 상태 | AgentCore Memory, DynamoDB, ElastiCache, S3 | Mem0, Letta(MemGPT), Zep, LangGraph checkpointer/store, Redis, Qdrant, Chroma, pgvector | 단기 vs 장기, 시맨틱 리콜, 스코프, 그래프 메모리 |
| L5 RAG / 지식베이스 | Bedrock Knowledge Bases, OpenSearch, Aurora pgvector, S3 Vectors | LlamaIndex, Haystack, RAGFlow, Unstructured, Docling, FAISS, LanceDB | 인제스천, 청킹, 임베딩, 하이브리드 검색, 리랭킹, 인용 |
| L6 런타임 / 샌드박스 | AgentCore Runtime, Code Interpreter, Browser, Lambda, ECS/EKS | Firecracker, Kata Containers, gVisor, E2B, Daytona, OpenHands runtime, Playwright, Browser-use, Lightpanda | 세션 격리, 셸/FS, 콜드스타트, 코드 실행, 브라우저 자동화 |
| L7 가드레일 / 정책 | Bedrock Guardrails, AgentCore Policy(Cedar/Dogwood), IAM | NeMo Guardrails, Guardrails AI, Llama Guard, LlamaFirewall, Presidio, OPA, Cedar, Casbin | 모더레이션, PII, 프롬프트 인젝션, 툴 호출 allow/deny |
| L8 관측성 / 평가 | AgentCore Observability, Evaluations, Optimization, CloudWatch, X-Ray | Langfuse, Arize Phoenix, LangSmith, OpenLLMetry, Helicone, W&B Weave, Ragas, DeepEval, promptfoo, Inspect AI | 트레이스/스팬, 토큰·비용, LLM-as-judge, 데이터셋, A/B, 프롬프트 최적화 |
| L9 신원 / 인증 | AgentCore Identity(Cognito/Okta/Entra/Auth0), IAM | Keycloak, Authentik, Ory, SPIRE/SPIFFE, Vault, OPA | OAuth2/OIDC, 토큰 교환, 에이전트별 자격증명, 최소권한 |
| L10 워크플로우 / 이벤트 | Step Functions, EventBridge, SQS/SNS | Temporal, Hatchet, Prefect, Dagster, Airflow, Windmill, Inngest | durable 실행, 재시도, 스케줄링, 이벤트 구동 |
| L11 결제 | AgentCore Payments(x402, MPP) | x402(Coinbase, 오픈 프로토콜) | 마이크로트랜잭션, 지갑, 지출한도, 구매자 승인 |
| L12 레지스트리 / 디스커버리 | AgentCore Registry | MCP Registry, Smithery, mcp.so, Docker MCP Catalog, Backstage | 카탈로그, 게시·리뷰·승인, 시맨틱+키워드 검색 |

### 로컬에서 Agent 구축할 때: 레이어별 로컬 대응

내 컴퓨터에서 먼저 만들 때 각 레이어가 쓰는 로컬 대안과, 프로덕션(AWS)으로 옮길 때의 대응.

| 레이어 | 로컬 개발 (내 머신) | AWS (프로덕션) |
|--------|----------------------|-----------------|
| L1 오케스트레이션 | LangGraph, CrewAI, OpenAI Agents SDK, 사용 중인 코딩 에이전트 하네스(omp, Claude Code) | Bedrock Agents, AgentCore Harness/Runtime |
| L2 모델 서빙 | Ollama, llama.cpp, LM Studio, vLLM, LiteLLM 프록시 | Bedrock, SageMaker |
| L3 툴 / MCP | stdio 로컬 MCP 서버, FastMCP, 셸/파일 툴 | AgentCore Gateway |
| L4 메모리 / 상태 | 파일, SQLite, LangGraph SqliteSaver, 로컬 Redis, Chroma | AgentCore Memory, DynamoDB, ElastiCache |
| L5 RAG | 로컬 벡터DB(Chroma, LanceDB, FAISS, sqlite-vec), 로컬 임베딩 | Bedrock Knowledge Bases, OpenSearch, Aurora pgvector |
| L6 런타임 / 샌드박스 | 로컬 프로세스, Docker, bubblewrap/gVisor, macOS sandbox | AgentCore Runtime(마이크로VM), Code Interpreter, Browser |
| L7 가드레일 | Presidio, NeMo Guardrails, 정규식 룰, 로컬 OPA | Bedrock Guardrails, AgentCore Policy |
| L8 관측성 | Docker로 띄운 Langfuse/Phoenix, OTel collector, 로그 파일 | AgentCore Observability, CloudWatch |
| L9 신원 | 환경변수, .env, OS 키체인, 1Password CLI, SSH 키 | AgentCore Identity, IAM |
| L10 워크플로우 | 로컬 스케줄러/cron, Temporal dev server, Prefect local | Step Functions, EventBridge |
| L11 결제 | 로컬 mock, x402 dev client | AgentCore Payments |
| L12 레지스트리 | 로컬 폴더(skills/, mcp.json) | AgentCore Registry |

- **그대로 가져가는 것:** 프레임워크, 툴 정의(MCP), 프롬프트, eval 세트.
- **바뀌는 것:** 모델 엔드포인트(base URL → Bedrock), 신원/비밀(env → IAM/AgentCore Identity), 샌드박스(프로세스 → 마이크로VM), 관측성(로컬 → OTel/CloudWatch).

### 핵심 요약

1. Agent 시스템은 오케스트레이션·모델 서빙·툴·메모리·검색·런타임·가드레일·관측성·신원·워크플로우·결제·레지스트리 레이어로 나뉜다.
2. AWS AgentCore는 이들을 관리형 모듈 서비스로 제공하고, 각 레이어에는 성숙한 오픈소스 대응이 있어 레이어 단위로 조합할 수 있다.
3. 프로토콜이 경계를 표준화한다: MCP(툴), A2A(에이전트 간), OpenTelemetry GenAI(관측성), x402(결제), Cedar/Dogwood(정책).

### Try next

- [ ] AgentCore Harness / Runtime의 마이크로VM 격리 깊게 보기
- [ ] LangGraph vs CrewAI vs OpenAI Agents SDK 비교
- [ ] OpenTelemetry + Langfuse로 에이전트 추적 실습

---

## 메모

학습 날짜: 2026-12-30. 출처: AWS AgentCore 문서, awesome-agent-infrastructure, Agent Stack Directory.
