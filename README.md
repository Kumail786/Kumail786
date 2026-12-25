# Kumail Raza

Senior AI engineer. I build production LLM agents and the systems around them: tool calling, RAG, guardrails, and evaluation that decides whether a change ships. Seven years in software, full-stack in Python, TypeScript and Next.js on AWS. Remote from Karachi, Pakistan, with a full EU workday and about 6 hours of US overlap.

## What I work on

- **Agents in production.** Multi-tenant agent platforms on AWS Bedrock (Claude) with AG2 and LangGraph, Pinecone retrieval and SSE streaming.
- **Evaluation before launch.** I ported a customer-support agent from Mastra to AG2 and gated the launch with a replay of 2,745 production conversations. Self-resolution (no human handoff) went from 76.1% to 96.4%.
- **Full-stack delivery.** FastAPI and Node back ends, React and Next.js front ends, AWS CDK infrastructure and migration-gated CI/CD.

## Open source

- **[evalgate](https://github.com/Kumail786/evalgate)**: a quality check that blocks AI updates which got worse. Worked out across 1.4 million simulated releases how many test runs a team needs to catch a quality drop; in real runs it caught 7 of 10 with no false alarms. AI grader checked against 4,600+ human judgments.
- **[support-agent-bench](https://github.com/Kumail786/support-agent-bench)**: customer-support agent with guardrails and human handoff on Sierra's tau2-bench. The benchmark caught a consent-check bug in my own guardrail; includes a pilot on where pre-launch conversation replay goes wrong.
- **[mcp-guard](https://github.com/Kumail786/mcp-guard)**: policy proxy for MCP tool calls (permission tiers, human approval, argument rules, audit log, injection screening). Stopped 79.8% of 13,400 harmful action variants in replay, and handled 3.35 million calls in a 3-hour soak test, with about 1.3 to 1.7 ms median overhead per call.
- **[llm-gateway-bench](https://github.com/Kumail786/llm-gateway-bench)**: streaming LLM gateway with routing, fallback, caching, rate limits and idempotency. 1,051,296 requests in a 3-hour soak with 10% upstream faults: 99.98% served, zero double billing; 4 workers add 10.3 ms p99 at 1,000 concurrent streams.
- **[pqcheckup](https://github.com/Kumail786/pqcheckup)**: post-quantum readiness scanner for websites, SSH and code. CLI, GitHub Action, hosted app at [pqcheckup.com](https://pqcheckup.com) and an MCP server. On [PyPI](https://pypi.org/project/pqcheckup/).
- **[jarvis](https://github.com/Kumail786/jarvis)**: a general-purpose AI operator for macOS that drives real apps and the browser.

## Stack

Python · TypeScript · FastAPI · Node.js · React · Next.js · AWS (Bedrock, CDK, ECS Fargate, Lambda, RDS, Cognito) · AG2 · LangGraph · MCP · PostgreSQL · Supabase · Redis · Pinecone

## Contact

[LinkedIn](https://www.linkedin.com/in/kumail-raza-rawjani/) · [Portfolio](https://kumail-portfolio-three.vercel.app) · kumailrawjani900@gmail.com
