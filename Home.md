<p align="center">
  <img src="https://raw.githubusercontent.com/manaplatform/mana-agent/main/logo.png" alt="Mana-Agent" width="100%" />
</p>

# Welcome to Mana-Agent

**Think beyond prompts. Build beyond boundaries.**

Mana-Agent is an open-source AI agent orchestration platform designed to transform human intentions into real, verifiable outcomes through autonomous execution, intelligent coding, specialized agents, and supervised tool operations.

**One goal. Multiple agents. Real tools. Verified results.**

## Overview

Unlike traditional AI assistants that stop at generating responses, Mana-Agent is designed to understand, plan, execute, verify, and adapt.

It provides an intelligent execution workspace for developers, researchers, engineers, and automation enthusiasts.

## Core Features

- **Autonomous Execution** — Adaptive execution loops that coordinate complex tasks.
- **Multi-Agent Architecture** — Specialized agents with clearly defined responsibilities.
- **Intelligent Coding Engine** — Repository exploration, implementation, debugging, and verification.
- **Repository Evidence Board** — Persistent and reusable repository knowledge.
- **TaskBoard** — Structured task management, dependencies, progress, and verification.
- **Live Steering** — Redirect active executions without restarting the entire workflow.
- **Execution Supervisor** — Supervised operations, checkpoints, and recovery.
- **Model Intelligence** — Native support for OpenAI Responses, Chat Completions, and Anthropic Messages APIs.
- **Tool Integration** — Shell, Git, browser, web research, APIs, and external services.
- **Terminal and Dashboard** — Interactive execution interfaces with observable agent activity.
- **Security and Approvals** — Configurable permissions for consequential operations.

## Architecture

Mana-Agent uses a hierarchical execution architecture:

| Component | Responsibility |
|---|---|
| Main Agent | Reasoning, decisions, coordination, and planning |
| Coding Agent | Investigation, implementation, debugging, and verification |
| Tool Runner | Deterministic tool execution and result reporting |
| TaskBoard | Tasks, dependencies, progress, and execution state |
| Evidence Board | Persistent repository intelligence |
| Execution Supervisor | Execution safety, recovery, and lifecycle management |

Investigation, coding, and verification operate as adaptive activities rather than a rigid, sequential pipeline.

## Execution Modes

| Mode | Purpose |
|---|---|
| AUTO | Autonomous implementation and feature integration |
| DEBUG | Focused investigation, bug fixing, and verification |
| PLAN | Reviewable implementation planning before approval |

## Getting Started

### Installation

Install Mana-Agent using pipx:

```bash
pipx install git+https://github.com/manaplatform/mana-agent.git
```

### Configuration

```bash
mana-agent --configure
```

### Start Mana-Agent

Navigate to your project directory:

```bash
cd /path/to/project
mana-agent
```

### Launch the Dashboard

```bash
mana-agent dashboard --root-dir .
```

## Execution Approval Modes

Mana-Agent provides three configurable approval modes:

| Mode | Behavior |
|---|---|
| Default | Interactive approval for consequential operations |
| Auto Approve Safe | Automatically approves classified safe operations |
| Full Access | Automatically approves supported operations within system security boundaries |

Full Access can be enabled explicitly:

```bash
mana-agent --full-access
```

Use Full Access only in trusted execution environments.

## Example Use Cases

- Build and integrate new software features.
- Investigate and resolve complex bugs.
- Understand unfamiliar codebases.
- Refactor existing software architecture.
- Automate development workflows.
- Analyze APIs and technical documentation.
- Coordinate complex multi-step engineering tasks.
- Run tests and verify implementation results.

## Documentation

Explore the official documentation to learn more about Mana-Agent:

- [[Project Documentation](https://github.com/manaplatform/mana-agent/tree/main/docs)](https://github.com/manaplatform/mana-agent/tree/main/docs)
- [[Configuration](https://github.com/manaplatform/mana-agent/blob/main/docs/05-configuration.md)](https://github.com/manaplatform/mana-agent/blob/main/docs/05-configuration.md)
- [[Execution Modes](https://github.com/manaplatform/mana-agent/blob/main/docs/plan-and-act-modes.md)](https://github.com/manaplatform/mana-agent/blob/main/docs/plan-and-act-modes.md)
- [[Native LLM Engine](https://github.com/manaplatform/mana-agent/blob/main/docs/native-llm-engine.md)](https://github.com/manaplatform/mana-agent/blob/main/docs/native-llm-engine.md)
- [[Repository Evidence Board](https://github.com/manaplatform/mana-agent/blob/main/docs/regressions/repository-evidence-orchestration.md)](https://github.com/manaplatform/mana-agent/blob/main/docs/regressions/repository-evidence-orchestration.md)
- [[Releases](https://github.com/manaplatform/mana-agent/releases)](https://github.com/manaplatform/mana-agent/releases)
- [[Issue Tracker](https://github.com/manaplatform/mana-agent/issues)](https://github.com/manaplatform/mana-agent/issues)

## Open Source & License

Mana-Agent is an open-source project developed by Mana Platform and distributed under the MIT License.

Contributions, feature requests, bug reports, and community feedback are welcome.

## Official Links

- [[GitHub Repository](https://github.com/manaplatform/mana-agent)](https://github.com/manaplatform/mana-agent)
- [[Download Latest Release](https://github.com/manaplatform/mana-agent/releases/latest)](https://github.com/manaplatform/mana-agent/releases/latest)
- [[Mana Platform](https://github.com/manaplatform)](https://github.com/manaplatform)

---

<p align="center">
  <strong>Mana-Agent</strong><br>
  From intention to execution. From execution to evidence.<br><br>
  <strong>Don't just prompt. Execute.</strong>
</p>