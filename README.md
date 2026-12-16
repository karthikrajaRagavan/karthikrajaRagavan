# Karthik Raja Ragavan

I design and build AI agents and the platforms around them: agent orchestration, tool safety, data products, and the
cloud plumbing that lets them run in production on GCP, AWS and Azure.

## What I work on

- **AI agents that are safe to put in front of users.** Approvals and limits are enforced in code and in the tools,
  not left to the prompt.
- **Measuring before deciding.** Cost, latency and quality are measured with a small harness before a design is
  chosen.
- **Platform foundations.** Service-to-service authentication without long-lived keys, CI/CD, and deployment that a
  team can operate.

## Selected projects

| Project | What it is |
|---|---|
| [data-product-builder](https://github.com/karthikrajaRagavan/data-product-builder) | An AI assistant that turns a business request into a governed data product: data contract, dbt model, preview with checks, and one pull request for the owner to approve. FastAPI, Google ADK, dbt, React. |
| [service-auth-federation](https://github.com/karthikrajaRagavan/service-auth-federation) | Service-to-service authentication without shared secrets: OIDC tokens verified against a JWKS, and workload identity federation for callers outside your cloud. Runs end to end on a laptop. |
| [prompt-caching-benchmark](https://github.com/karthikrajaRagavan/prompt-caching-benchmark) | A harness that measures what prompt caching saves (cached tokens, latency, cost) across different prompt layouts. |
| [voice-agent-starter](https://github.com/karthikrajaRagavan/voice-agent-starter) | A minimal voice-in, text-out agent: the browser records a turn, the server transcribes it, and an agent with tools streams back the answer. |
| [Retail_Insights_Assistant](https://github.com/karthikrajaRagavan/Retail_Insights_Assistant) | A multi-agent system for retail sales analytics: natural-language questions to SQL to insights, with guardrails. Google ADK, DuckDB. |

## Tools I use most

Python · FastAPI · Google ADK · Gemini · dbt · Databricks · DuckDB · React and TypeScript · Docker and Kubernetes ·
GCP · AWS · Azure
