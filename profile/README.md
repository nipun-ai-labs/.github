# Nipun AI Labs

**Enterprise AI Platforms · LLM Inference · Agentic AI · Cloud Engineering**

An independent engineering lab by Nipun Bahri, exploring how
AI systems are built, deployed, evaluated, secured and operated
in enterprise environments.

## Engineering Focus

- Enterprise AI gateways and multi-provider routing
- Kubernetes-native LLM inference
- Agent runtimes and tool orchestration
- LLM evaluation and performance benchmarking
- AI security, governance and observability
- Cloud-native infrastructure and automation

## Featured Projects

| Project | Focus |
|---|---|
| [Enterprise AI Gateway](https://github.com/nipun-ai-labs/enterprise-ai-gateway) | LiteLLM, authentication, guardrails and model routing |
| [Kubernetes AI Inference](https://github.com/nipun-ai-labs/kubernetes-ai-inference) | Self-hosted LLMs, llama.cpp and Kubernetes |
| [LLM Evaluation Platform](https://github.com/nipun-ai-labs/llm-evaluation-platform) | Model benchmarking and regression testing |
| [Agent Runtime Lab](https://github.com/nipun-ai-labs/agent-runtime-lab) | LangGraph, agent execution and tool orchestration |
| [AI Meal Intelligence Coach](https://github.com/nipun-ai-labs/ai-meal-intelligence-coach) | Personalized multimodal AI application |
| [AI Meal Frontend](https://github.com/nipun-ai-labs/ai-meal-frontend) | React-based AI application interface |

## Target Platform Architecture

```mermaid
flowchart TD
    A[AI Applications] --> B[Agent Runtime]
    B --> C[Enterprise AI Gateway]
    B --> D[MCP Tools]
    C --> E[Azure AI Foundry]
    C --> F[AWS Bedrock]
    C --> G[Kubernetes Inference]
    H[LLM Evaluation Platform] --> C
    C --> I[Observability]
    G --> I
```

The architecture represents the intended integration across
projects. Individual components are at different stages of
implementation.

## Technology Stack

| Domain | Technologies |
|---|---|
| Cloud | Azure, AWS |
| Infrastructure | Kubernetes, Terraform, Docker, Helm |
| AI Gateway | LiteLLM |
| AI Models | GPT, Claude, Qwen |
| Inference | llama.cpp, Ollama |
| Agent Engineering | LangGraph, Python |
| Data | PostgreSQL, Supabase |
| Automation | GitHub Actions |
| Application Development | Python, FastAPI, React |

## Engineering Principles

- Security by design
- Infrastructure as code
- Provider-independent architecture
- Reproducible deployments
- Measurable model quality
- Cost-aware infrastructure
- Automated testing and reliability

## Current Roadmap

- [ ] Multi-provider AI gateway integration
- [ ] GPU inference on Azure Kubernetes Service
- [ ] vLLM deployment and optimization
- [ ] MCP gateway and tool governance
- [ ] End-to-end AI observability
- [ ] Automated model quality regression testing across providers
- [ ] AI infrastructure cost benchmarking

## About

Maintained by [Nipun Bahri](https://github.com/BahriNipun).

Exploring enterprise AI platform engineering, distributed
systems and cloud-native infrastructure through practical,
independent engineering projects.

All projects are personal engineering initiatives and are
independent of my employer.
