# Karthik Ragavan

**Principal AI Scientist · AI/ML Architect** · Bengaluru, India

I take AI from problem to production and own it end to end: architecture, reliability targets, and the trade-offs
between cost and latency. My work covers agentic systems, multi-tenant retrieval, model serving and the platform
engineering that keeps them running, including in regulated banking and fintech.

## Focus

- **Agentic systems:** Google ADK, LangChain and LangGraph, MCP and A2A, with approvals and limits enforced in code
  and in the tools, not left to the prompt.
- **Retrieval:** multi-tenant RAG, hybrid search (vector plus BM25, rank fusion, reranking), PostgreSQL with pgvector.
- **Models:** tiered LLM and SLM strategy, fine-tuning (LoRA, QLoRA), GPU serving with vLLM, and evaluation with
  ground truth and LLM-as-judge.
- **Infrastructure as code:** Terraform for cloud resources, Helm charts and ArgoCD GitOps for Kubernetes releases,
  and CI/CD with GitHub Actions and Jenkins.
- **Production:** SLO-driven design, load testing, disaster recovery and observability across GCP, AWS and Azure.

## Selected projects

| Project | What it is |
|---|---|
| [data-product-builder](https://github.com/karthikrajaRagavan/data-product-builder) | An AI assistant that turns a business request into a governed data product: data contract, dbt model, preview with checks, and one pull request for the owner to approve. FastAPI, Google ADK, dbt, React. |
| [multicloud-k8s-gitops-iac](https://github.com/karthikrajaRagavan/multicloud-k8s-gitops-iac) | One AI service on GKE, EKS and AKS as code: Terraform modules with a shared contract across the three clouds, a Helm chart, ArgoCD GitOps with automatic dev and approved prod releases, and CI/CD in GitHub Actions and Jenkins with no cloud keys. |
| [service-auth-federation](https://github.com/karthikrajaRagavan/service-auth-federation) | Service-to-service authentication without shared secrets: OIDC tokens verified against a JWKS, and workload identity federation for callers outside your cloud. Runs end to end on a laptop. |
| [prompt-caching-benchmark](https://github.com/karthikrajaRagavan/prompt-caching-benchmark) | A harness that measures what prompt caching saves (cached tokens, latency, cost) across different prompt layouts. |
| [voice-agent-starter](https://github.com/karthikrajaRagavan/voice-agent-starter) | A minimal voice-in, text-out agent: the browser records a turn, the server transcribes it, and an agent with tools streams back the answer. |
| [Retail_Insights_Assistant](https://github.com/karthikrajaRagavan/Retail_Insights_Assistant) | A multi-agent system for retail sales analytics: natural-language questions to SQL to insights, with guardrails. Google ADK, DuckDB. |

## Research and recognition

- *Mind the Gaps: A Hybrid OCR-LLM Architecture for Advanced Document Extraction*. Layout-aware OCR combined with LLM
  validation. Manuscript in preparation.
- Explainable AI and applied reinforcement learning research for fintech and healthcare. First Prize, Fiddler.ai XAI
  Research Competition (2022).

## Community and events

Events and workshops I have taken part in:

- **Red Hat, llm-d:** distributed LLM inference on Kubernetes
- **Google Cloud, Vertex AI:** building and serving models and agents on Vertex AI
- **Meta Developer Circles:** agentic AI workshop and developer challenge
- **PyTorch Conference India**
- **AWS AI Conclave, Bangalore**

I have also presented an enterprise GenAI platform in 30+ executive showcases.

## Tools I use most

Python · FastAPI · PyTorch · Google ADK · LangGraph · vLLM · PostgreSQL and pgvector · dbt · Databricks · Kafka ·
Kubernetes · Helm · Terraform · ArgoCD · GitHub Actions · GCP · AWS · Azure

## Find me

[LinkedIn](https://www.linkedin.com/in/karthik-raja-0556851b5/)
