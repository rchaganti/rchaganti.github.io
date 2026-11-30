# The AAIF Ecosystem: 10 Projects, One Agent Stack


In December 2025, the [Linux Foundation](https://www.linuxfoundation.org/) launched the [Agentic AI Foundation (AAIF)](https://aaif.io/) with three projects: Anthropic's Model Context Protocol (MCP), Block's goose and OpenAI's AGENTS.md. As of November 30, 2026, AAIF hosts ten projects. It is not just a list of projects donated to AAIF but should be seen as one agent stack. 

In general, every agent platform has to answer the same handful of questions:

- What does the agent know before it starts?
- How does it reach models, tools and other agents?
- Who governs that traffic?
- Where does the agent run its code, and where does it learn?

Each AAIF project answers one of these questions. In this article, part of a series on AAIF-hosted projects, I intend to map all ten existing projects onto that stack, show where they connect and overlap, and suggest where to start depending on what you build. In this series, I work through the projects hands-on, from an infrastructure architect's point of view: deployment, governance and running them in production.

AAIF grew in five steps, and each filled a gap: first tool use, then traffic, then agent-to-agent communication, then a second gateway, then skills, model APIs, sandboxes and training in one go.

| When | Project | Contributed by | Gap it filled |
| --- | --- | --- | --- |
| Dec 9, 2025 | MCP, goose, AGENTS.md | Anthropic, Block, OpenAI | Tool access, a reference agent, repo instructions for coding agents |
| Jun 4, 2026 | agentgateway | Solo.io | A gateway built for agent traffic |
| Aug 17, 2026 | A2A | Google, via the Linux Foundation | Agents talking to other agents |
| Sep 9, 2026 | Agent Router (formerly Envoy AI Gateway) | Tetrate, Bloomberg | An Envoy-based gateway for models and MCP tools |
| Oct 22, 2026 | Agent Skills, Open Responses, OpenEnv, OpenSandbox | Anthropic, OpenAI, Hugging Face, Alibaba | Reusable know-how, a common model API, training environments, safe execution |

The last wave matters most for the shape of the stack. Before October, AAIF covered how agents connect. After it, AAIF also covers what agents know, how they call models, where they run code and how they are trained.

## The agent stack

{{< figure src="/images/aaif-10-overview.png" width="500" >}}  {{< load-photoswipe >}}

Reading this image top down, we see knowledge entering the agent from above. The agent runs code in one environment and learns in another. Every call it makes to a model, a tool or another agent crosses the gateway layer. goose sits in the runtime slot because it is the runtime AAIF hosts; any agent framework can take its place. Five of the ten are specifications, and five are running software. Keep that split in mind: you contribute to a spec through proposals, SDKs and conformance work, and to software through code, docs and deployment guides.

### What the agent knows

[AGENTS.md](https://github.com/agentsmd/agents.md) is a plain Markdown file in a repository that tells coding agents how the project works: how to build, test and follow its conventions. It always loads and is deliberately simple.

[Agent Skills](https://github.com/agentskills/agentskills) packages instructions, scripts and resources into a folder that an agent loads only when a task needs it. Anthropic launched it in 2025 and donated it in October 2026; more than 70 agent platforms support the format. The difference from AGENTS.md is timing: AGENTS.md is context for every turn; a skill is a procedure pulled in on demand.

### The agent

[goose](https://github.com/aaif-goose/goose) is an open-source agent written in Rust, with a desktop app, a CLI and an API. It works with 15+ model providers, runs reusable YAML workflows called recipes, and can spawn subagents. Within AAIF it plays a second role: it is where new MCP ideas, such as MCP Apps and the Agent Client Protocol (ACP), reach real users first. goose is not the only runtime you can use with the rest of the stack; it is the one AAIF hosts.

### How the agent reaches models

[Open Responses](https://github.com/openresponses/openresponses) is an open specification for a multi-provider LLM API, based on OpenAI's Responses API. It defines a shared request and response schema, consistent streaming events and tool calls, with provider-specific extensions named so they don't collide. Databricks Model Serving and Vercel AI Gateway already expose it. Because it lives at the API layer, adopting it needs no change to the models themselves.

### How the agent connects

[MCP](https://github.com/modelcontextprotocol) connects agents to tools and data. The 2026-07-28 release is its biggest revision since launch: the protocol core is now stateless, with no initialize handshake and no session id. Requests carry Mcp-Method and Mcp-Name headers, and an Extensions track brings in Tasks for long-running work and MCP Apps for interactive UIs.

[A2A](https://github.com/a2aproject/A2A) connects agents to other agents across frameworks and vendors. Each agent publishes an agent card describing what it can do and how to reach it, which enables discovery and task delegation. Google launched A2A in April 2025; version 1.0 shipped in March 2026 and it joined AAIF in August.

A simple rule: MCP is how an agent uses a tool; A2A is how an agent hands work to a peer.

### Who governs the agent traffic

[agentgateway](https://github.com/agentgateway/agentgateway) is a control plane plus a data plane written in Rust. It handles MCP, A2A, LLM, HTTP and gRPC traffic through one gateway, with authentication, RBAC, rate limits and observability. Solo.io built it using lessons from Istio's ztunnel.

[Agent Router](https://github.com/theagentrouter/agent-router), formerly Envoy AI Gateway, is a control plane on top of Envoy. Developers get an OpenAI-compatible model API and an MCP gateway; platform teams get token limits, provider routing and automatic failover. It arrived at AAIF with stable 1.x releases and production users including Bloomberg, Tencent Cloud and Nutanix.

This is a real overlap, and it comes from different directions.

|               | agentgateway                                                 | Agent Router                                                 |
| ------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Data plane    | New, written in Rust                                         | Envoy ("Agent Router controls, Envoy carries")               |
| Traffic       | MCP, A2A, LLM, HTTP, gRPC                                    | OpenAI-compatible model API, MCP                             |
| Design centre | One gateway for API and agent traffic, per-session tool authorization | Platform controls on a proven proxy: token limits, provider failover |
| Lineage       | Solo.io, Istio ambient (ztunnel)                             | Bloomberg and Tetrate, a former Envoy sub-project            |

If you already run Envoy Gateway, Agent Router fits what you have. If you want one proxy for agent-to-agent, tool and ordinary API traffic, agentgateway is built for that. I will cover both in the same workload later in this series.

### Where the agent runs and learns

[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) gives AI applications isolated places to run code. Its protocol is a set of OpenAPI specifications: a lifecycle API to create, pause, snapshot and delete sandboxes, and an execution API to run commands, handle files and keep sessions open. A small daemon, execd, runs inside each sandbox, with Docker and Kubernetes backends behind the same interface.

[OpenEnv](https://github.com/huggingface/OpenEnv) is a framework and hub for reinforcement-learning environments. Each environment is a containerized service with a Gym-style API: `reset()` starts an episode, `step()` submits an action, `state()` reads state. Some environments expose their tools over MCP. Its contributors include Hugging Face, Microsoft, Meta-PyTorch and Modal.

## How projects grow at AAIF

AAIF admits projects at one of three stages: **Sandbox**, **Growth** and **Impact**. Sandbox arrived in September 2026 for projects that are early but real: a working implementation, an active named maintainer, and early outside interest.

To move from Sandbox to Growth, a project needs production use by two unaffiliated organizations, commits from two or more organizations over six months, and a growth plan accepted by a Technical Committee sponsor. Sandbox projects get a six-month check-in and a twelve-month review, and AAIF does not fund them. For anyone choosing what to build on, this matters more than any single feature: the stage tells you how many organizations stand behind a project, not just which one donated it.

## Where to start

Pick the layer closest to what you build, run that project from its own docs, and only then branch out.

| If you build | Start with | First step |
| --- | --- | --- |
| Apps and agents | [MCP](https://github.com/modelcontextprotocol), then [goose](https://github.com/aaif-goose/goose) | Write a small MCP server in your SDK of choice and connect it to goose |
| Coding workflows | [AGENTS.md](https://github.com/agentsmd/agents.md), [Agent Skills](https://github.com/agentskills/agentskills) | Add an AGENTS.md to a repo you own; package one repeated task as a skill |
| Multi-agent systems | [A2A](https://github.com/a2aproject/A2A) | Publish an agent card for one agent and call it from another framework |
| Platforms and infrastructure | [agentgateway](https://github.com/agentgateway/agentgateway), [Agent Router](https://github.com/theagentrouter/agent-router) | Put a gateway in front of one MCP server and one model provider |
| Secure execution | [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | Run its Docker backend locally, then try the Kubernetes backend |
| Model APIs | [Open Responses](https://github.com/openresponses/openresponses) | Read the spec against the API your app already uses |
| Training and evaluation | [OpenEnv](https://github.com/huggingface/OpenEnv) | Run one environment and step through an episode |

To contribute, the easiest first rung is the same everywhere: follow the getting-started docs exactly and file or fix whatever trips you up. Each repo's CONTRIBUTING.md has the rest. For the wider ecosystem, the [AAIF landscape](https://github.com/aaif/aaif-landscape) maps the projects around these ten.

Follow this series to learn more about AAIF projects.

