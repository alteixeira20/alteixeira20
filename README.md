![AlexandreTeixeira.dev | AI-Augmented Product Engineer](https://github.com/user-attachments/assets/eacc5ff5-ddf3-41a1-9556-47055fbb9fc2)

**Lead Maintainer at [Odysseus](https://github.com/odysseus-dev/odysseus) · Founder & Product Engineer at [Anvilary Tools](https://anvilary.tools)**

Software Architecture · AI Agent Systems · Product Engineering · Monolith Decomposition · Application Security · Test Automation

[**Portfolio ↗**](https://alexandreteixeira.dev/) · [**LinkedIn ↗**](https://www.linkedin.com/in/alexandreteixeira20/) · [**Anvilary Tools ↗**](https://anvilary.tools/)

---

[Current Work](#current-work) · [Engineering Focus](#engineering-focus) · [Engineering Toolkit](#engineering-toolkit) · [Engineering Principles](#engineering-principles) · [42 Porto](#systems-foundation)

---

## About

I design, build, modernize, and maintain software end to end, from architectural design and implementation to automated testing, security review, infrastructure, deployment, and ongoing maintenance.

A significant part of my work involves **decomposing tightly coupled systems into modular, maintainable architectures**: identifying meaningful component boundaries, establishing clear ownership, consolidating fragmented execution paths, defining explicit contracts, and making behavior independently verifiable.

I also build complete software products around practical problems, combining full-stack development, systems engineering, AI infrastructure, and reproducible delivery.

AI is an integral part of my engineering workflow. I use coding agents for research, implementation, verification, review, and coordination, with deliberate attention to context efficiency, execution overhead, reproducibility, and technical accountability.

> [!IMPORTANT]
> **Agent output is a candidate, not evidence of correctness.**
>
> I use AI to accelerate engineering work while retaining technical judgment, independent verification, and responsibility for the result.

<sub>**Brainstorm → Architect → Build → Test → Audit → Iterate → Ship**</sub>

---

## Current Work

### [Odysseus ↗](https://github.com/odysseus-dev/odysseus)

**Lead Maintainer** · Open-Source AI Systems

I contribute to the architecture, security, reliability, and continued evolution of a self-hosted, open-source AI workspace.

My responsibilities span software architecture, AI execution infrastructure, model and provider integrations, application security, runtime reliability, testing strategy, pull request review, and maintainer coordination.

A significant area of my current work is **decomposing and consolidating AI harness infrastructure** into cohesive, reusable, and independently verifiable components with explicit security boundaries and predictable execution lifecycles.

`Software Architecture` `AI Harnesses` `Application Security` `Reliability` `Open Source`

<details>
<summary><b>Engineering responsibilities and architectural focus</b></summary>

<br>

| Area | Engineering responsibilities |
| :--- | :--- |
| **Architecture** | System decomposition, modularization, component ownership, stable interfaces, and behavior-preserving modernization. |
| **AI Infrastructure** | Agent harnesses, execution engines, model and provider integrations, tool orchestration, and execution lifecycles. |
| **Security** | Application security, authorization, trust boundaries, capability-aware execution, and defensive engineering. |
| **Reliability** | Durable execution, resource management, predictable state transitions, fault handling, and recovery. |
| **Validation** | Automated regression testing, integration validation, reproducible environments, and independent runtime verification. |
| **Maintainership** | Pull request review, architectural decisions, maintainer coordination, regression prevention, and release quality. |

#### Current architectural direction

My work includes the modernization of tightly coupled AI execution infrastructure, with particular attention to:

- Consolidating fragmented execution paths into cohesive runtime components.
- Establishing explicit component responsibilities and stable contracts.
- Separating provider-specific behavior from shared execution infrastructure.
- Preserving security and authorization boundaries across execution paths.
- Improving execution lifecycle management, durable state, and recovery.
- Making components independently testable and observable.
- Preserving existing functionality throughout architectural migration.

The objective is to make complex AI systems easier to understand, extend, validate, and operate without sacrificing existing capabilities.

These areas represent ongoing engineering work rather than a claim that every architectural improvement has already shipped.

</details>

<br>

[**Explore Odysseus ↗**](https://github.com/odysseus-dev/odysseus) · [GitHub Organization](https://github.com/odysseus-dev)

---

### [Anvilary Tools ↗](https://anvilary.tools)

**Founder & Product Engineer** · Independent Software Ecosystem

Anvilary Tools brings together practical software built around real engineering, productivity, and AI-assisted development workflows.

I work across the complete product lifecycle, from identifying problems and defining requirements to architectural design, implementation, automated validation, security review, production deployment, and continued maintenance.

The ecosystem emphasizes **local-first ownership, privacy-conscious design, maintainable architecture, predictable behavior, and reproducible delivery**.

`Product Engineering` `Local-First` `Developer Tooling` `MCP` `Self-Hosted`

#### Product ecosystem

| Product | Purpose | Explore |
| :--- | :--- | :--- |
| **[RoadForge](https://github.com/Anvilary/RoadForge)** | Local-first roadmap planning, task dependencies, progress tracking, portable exports, and optional collaboration. | [Application](https://roadforge.anvilary.tools) |
| **[CVForge](https://github.com/Anvilary/CVForge)** | Browser-local CV creation, live PDF preview, document export, and transparent ATS-style analysis. | [Application](https://cvforge.anvilary.tools) |
| **[OdyTor](https://github.com/Anvilary/Odytor)** | Self-hosted GitHub MCP server for engineering review, CI diagnosis, isolated validation, and revision-guarded maintenance. | [Repository](https://github.com/Anvilary/Odytor) |
| **[Workbench](https://github.com/Anvilary/Workbench)** | Local-first desktop workspace combining coding agents, persistent terminals, split-pane workflows, and native Chromium browsing. | [Repository](https://github.com/Anvilary/Workbench) |

<details>
<summary><b>Product architecture and engineering details</b></summary>

<br>

#### RoadForge

**Local-first roadmap planning and collaboration.**

Designed for developers, technical teams, and AI agents organizing complex initiatives into structured, dependency-aware roadmaps.

Engineering areas:

- Local-first application state and portable backups.
- Structured phases, tasks, dependencies, and progress tracking.
- Optional role-scoped collaboration and synchronization.
- Frontend and backend service boundaries.
- Typed API contracts and MCP integration.
- Containerized deployment and production validation.

**Technology:** Next.js · React · TypeScript · FastAPI · PostgreSQL · Redis · Docker · MCP

[Application](https://roadforge.anvilary.tools) · [Source](https://github.com/Anvilary/RoadForge) · [Demonstration](https://github.com/Anvilary/RoadForge/issues/96)

---

#### CVForge

**Privacy-conscious CV creation and document analysis.**

A browser-local CV builder with structured editing, live PDF preview, portable document backups, and transparent ATS-style analysis without server-side CV storage.

Engineering areas:

- Browser-local document persistence.
- Structured document models and schema validation.
- Worker-based PDF generation and rendering.
- Machine-readable PDF export.
- Embedded session recovery and portable JSON backups.
- Deterministic document analysis and explainable feedback.
- Privacy-focused runtime and network validation.

**Technology:** Next.js · React · TypeScript · Web Workers · PDF.js · React PDF · Vitest · Playwright

[Application](https://cvforge.anvilary.tools) · [Source](https://github.com/Anvilary/CVForge) · [Demonstration](https://github.com/Anvilary/CVForge/issues/4)

---

#### OdyTor

**Revision-aware GitHub engineering infrastructure for AI agents.**

A self-hosted Model Context Protocol server designed to support maintainers and AI-assisted engineering workflows through bounded evidence, reproducible validation, and guarded operations.

Engineering areas:

- Context-conscious pull request evidence.
- CI failure diagnosis and revision-correlated investigation.
- Disposable engineering workspaces.
- Isolated test and browser validation.
- Revision-aware GitHub operations.
- Explicit capability and authorization boundaries.
- Guarded plan-then-apply maintenance workflows.

**Technology:** Python · Git · GitHub API · MCP · Containerized Execution · Automated Testing

[Source](https://github.com/Anvilary/Odytor) · [Getting Started](https://github.com/Anvilary/Odytor#quick-start)

---

#### Workbench

**A local-first desktop workspace for AI-assisted software development.**

Workbench brings locally installed coding agents, persistent terminal sessions, project organization, and native Chromium browsing into a unified Linux desktop environment.

Engineering areas:

- Electron desktop architecture.
- Persistent and independently supervised PTY sessions.
- Process lifecycle and resource management.
- Multi-project and split-pane workspace organization.
- Native Chromium browser integration.
- Isolated browser profiles and local application state.
- IPC, runtime validation, and Linux desktop integration.

**Technology:** Electron · React · TypeScript · Node.js · Chromium · Linux · PTY · IPC

[Source](https://github.com/Anvilary/Workbench) · [Getting Started](https://github.com/Anvilary/Workbench#installation-and-launch) · [Demonstration](https://github.com/Anvilary/Workbench/issues/32)

</details>

<details>
<summary><b>Product ownership and engineering responsibilities</b></summary>

<br>

| Stage | Responsibilities |
| :--- | :--- |
| **Discovery** | Problem definition, research, requirements, product direction, and technical feasibility. |
| **Architecture** | System boundaries, component ownership, contracts, persistence, security, and integration design. |
| **Implementation** | Frontend, backend, desktop applications, developer tooling, and infrastructure. |
| **Validation** | Unit, integration, runtime, browser, security, performance, and regression testing. |
| **Review** | Independent verification, architectural review, risk assessment, and evidence-based release decisions. |
| **Delivery** | CI/CD, reproducible environments, containerization, and self-hosted deployment. |
| **Maintenance** | Production verification, debugging, modernization, reliability improvements, and controlled iteration. |

My objective is to build useful software with clear responsibilities, understandable behavior, and foundations that remain maintainable as products evolve.

</details>

<br>

<sub>Current Anvilary-owned product code is distributed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/), with applicable upstream license terms and previously granted rights preserved.</sub>

[**Explore Anvilary Tools ↗**](https://anvilary.tools) · [GitHub Organization](https://github.com/Anvilary)

---

## Engineering Focus

My engineering work combines architectural design, AI systems, product development, security, and rigorous verification.

| Discipline | Engineering objective |
| :--- | :--- |
| **Software Architecture** | Make complex systems understandable, maintainable, and safe to evolve. |
| **AI Systems & Agent Infrastructure** | Build predictable, recoverable, and permission-aware execution infrastructure. |
| **Product Engineering** | Transform practical problems into reliable, usable software. |
| **Application Security** | Preserve trust boundaries and enforce explicit authorization. |
| **Testing & Verification** | Establish correctness through reproducible, inspectable evidence. |
| **Systems Reliability** | Make execution predictable, failures observable, and recovery controlled. |
| **Engineering Leadership** | Coordinate technical work, review architectural decisions, and maintain delivery quality. |

<details>
<summary><b>Explore my technical focus in greater detail</b></summary>

<br>

#### Software Architecture & Modernization

I enjoy getting into complex codebases, understanding how everything fits together, and making them easier to maintain and extend.

My architectural work focuses on:

- Monolith decomposition and modular architecture.
- Reducing unnecessary coupling.
- Establishing cohesive components and clear ownership.
- Defining stable interfaces and explicit contracts.
- Consolidating duplicate execution paths.
- Behavior-preserving architectural migrations.
- Avoiding premature abstractions and speculative complexity.

I care about what actually runs in production, not just what looks clean in a diagram.

#### AI Systems & Agent Infrastructure

I use AI as part of a deliberate engineering workflow rather than as a substitute for engineering judgment.

Areas of work include:

- AI agent harnesses and execution engines.
- Model and provider integrations.
- Tool orchestration and MCP infrastructure.
- Context engineering and execution efficiency.
- Agent coordination and parallel development.
- Durable execution state and recovery boundaries.
- Permission-aware automation.
- Independent review of AI-generated implementations.
- Reproducible evaluation and validation workflows.

The objective is to improve both engineering productivity and the quality of delivered software.

#### Application Security & Systems Reliability

Security and reliability are architectural concerns, not final-stage checklists.

I focus on:

- Trust boundaries and explicit authorization.
- Input validation and stable contracts.
- Defensive engineering.
- Process and resource lifecycle management.
- Predictable state transitions.
- Failure isolation and recovery.
- Concurrency and compatibility.
- Observable failure modes.
- Regression-resistant changes.

Changes should preserve existing security properties rather than bypass them for convenience.

#### Test Automation & Independent Verification

I treat automated testing and independent validation as core engineering tools.

My approach includes:

- Unit and integration testing.
- Runtime and end-to-end validation.
- Regression testing and browser automation.
- Fault injection and failure reproduction.
- Security and authorization tests.
- Lifecycle and concurrency testing.
- Reproducible execution environments.
- Revision-aware validation.
- Evidence-based release gates.

Passing CI is valuable evidence, but it does not automatically establish correctness, security, or production readiness.

#### Product Engineering & Technical Delivery

I approach product development as a complete engineering lifecycle, rather than a collection of isolated implementation tasks.

Areas of work include:

- Product discovery and technical requirements.
- Architectural design and technical trade-offs.
- Full-stack and desktop application development.
- Local-first data ownership.
- API and integration architecture.
- Continuous integration and delivery.
- Self-hosted infrastructure.
- Production validation and ongoing maintenance.

The goal is to deliver useful software while preserving the ability to improve it safely.

</details>

---

## Engineering Toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | `C` `C++` `Python` `TypeScript` `JavaScript` |
| **Frontend** | `React` `Next.js` `HTML` `CSS` `Tailwind CSS` `Browser APIs` |
| **Desktop** | `Electron` `Node.js` `Chromium` |
| **Backend** | `FastAPI` `PostgreSQL` `Redis` `REST APIs` |
| **Infrastructure** | `Linux` `Docker` `Git` `GitHub Actions` `Nginx` |
| **AI & Agents** | `LLM Integration` `MCP` `Agent Harnesses` `Coding Agents` |
| **Testing** | `Playwright` `Vitest` `pytest` |
| **Systems** | `Unix` `Networking` `Concurrency` `IPC` `PTY` |

<details>
<summary><b>Architecture, systems, and engineering practices</b></summary>

<br>

| Discipline | Practices |
| :--- | :--- |
| **Architecture** | Modularization, component ownership, API design, explicit contracts, architectural migration, and dependency management. |
| **State & Persistence** | Local-first storage, structured data, schema validation, durable state, and recovery. |
| **Systems Programming** | Process management, networking, IPC, parsers, memory management, and nonblocking I/O. |
| **AI Infrastructure** | Agent coordination, execution lifecycles, context optimization, provider integration, and tool orchestration. |
| **Security** | Trust boundaries, authorization, defensive design, permission-aware execution, and isolation. |
| **Reliability** | Resource management, concurrency, fault handling, predictable transitions, and observability. |
| **Delivery** | CI/CD, containerized environments, self-hosted infrastructure, and reproducible deployments. |
| **Verification** | Regression testing, integration validation, runtime testing, browser automation, and independent review. |

</details>

<br>

**What I optimize for:** correctness, maintainability, security, predictable execution, useful abstractions, and systems that remain understandable after they ship.

---

## Engineering Principles

I approach software engineering through technical ownership, deliberate architecture, and evidence-based decision-making.

| Principle | Approach |
| :--- | :--- |
| **Correctness before convenience** | Understand the problem, verify assumptions, and address root causes. |
| **Architecture with purpose** | Prefer cohesive components and abstractions justified by actual requirements. |
| **Evidence before conclusions** | Validate assumptions through reproducible tests, review, and runtime evidence. |
| **Security by design** | Treat authorization, trust boundaries, and data ownership as architectural concerns. |
| **Predictable execution** | Design explicit lifecycles, observable failures, and recoverable systems. |
| **Engineering accountability** | Use AI to accelerate work without delegating responsibility for correctness. |
| **Useful delivery** | Solve real problems without introducing speculative complexity. |

<details>
<summary><b>My approach to engineering decisions</b></summary>

<br>

#### Correctness before convenience

Understand the existing behavior, inspect relevant contracts, verify assumptions, and address root causes rather than symptoms.

A smaller implementation is not automatically better if it introduces ambiguity, weakens security, or makes failures harder to recover from.

#### Architecture with purpose

Prefer cohesive components, meaningful boundaries, clear ownership, and abstractions justified by actual requirements.

Avoid oversized modules, unnecessary fragmentation, premature abstractions, and speculative scaling.

#### Evidence before conclusions

Treat assumptions, agent-generated implementations, and proposed architectural improvements as hypotheses to verify.

Automated tests, independent review, runtime observations, and reproducible validation should inform engineering decisions.

#### Security by design

Treat authorization, trust boundaries, data ownership, isolation, and failure behavior as fundamental architectural concerns.

Security should remain enforceable throughout the execution lifecycle.

#### Predictable and recoverable systems

Design explicit state transitions, observable failures, controlled resource lifecycles, and deterministic recovery where possible.

Systems should behave predictably during both normal execution and failure.

#### AI with engineering accountability

Use AI to accelerate research, implementation, testing, coordination, and review.

Keep engineering decisions, verification, and responsibility under human control.

#### Useful delivery over unnecessary complexity

Build software that solves real problems.

Prioritize correctness, maintainability, useful delivery, and the ability to evolve safely over complexity introduced without evidence of need.

</details>

---

## Systems Foundation

### [42 Porto ↗](https://www.42porto.com/)

**Common Core · Software & Systems Engineering**

My engineering foundation comes from hands-on work in C, C++, Unix systems, algorithms, networking, and low-level software development.

The project-based curriculum complements my product engineering and AI systems work with practical knowledge of how software behaves at the operating-system and runtime levels.

I complement project requirements with additional testing, debugging, and validation tooling to make behavior observable, failures reproducible, and implementations easier to reason about.

`C` `C++` `Unix` `Networking` `Concurrency` `Memory Management`

<details>
<summary><b>Systems programming and technical foundations</b></summary>

<br>

| Area | Practical experience |
| :--- | :--- |
| **Programming** | C, C++, memory management, resource ownership, and low-level debugging. |
| **Unix Systems** | Processes, signals, file descriptors, pipes, and interprocess communication. |
| **Networking** | Sockets, HTTP protocol handling, client lifecycles, nonblocking I/O, and event-driven architectures. |
| **Algorithms** | Data structures, sorting, parsing, and algorithmic problem-solving. |
| **Concurrency** | Threads, synchronization, resource coordination, and concurrent execution. |
| **Graphics** | Rendering, graphical applications, and mathematical foundations. |
| **Validation** | Runtime debugging, memory checks, stress testing, and reproducible integration tests. |

My systems-programming experience informs how I approach higher-level application architecture, particularly resource ownership, execution lifecycles, failure handling, networking, and predictable behavior.

</details>

<br>

[**Explore my 42 projects ↗**](./42_projects.md)

---

## Connect

| Platform | Destination |
| :--- | :--- |
| **Personal Portfolio** | [alexandreteixeira.dev](https://alexandreteixeira.dev/) |
| **LinkedIn** | [Alexandre Teixeira](https://www.linkedin.com/in/alexandreteixeira20/) |
| **Email** | [general@alexandreteixeira.dev](mailto:general@alexandreteixeira.dev) |
| **Anvilary Tools** | [anvilary.tools](https://anvilary.tools/) |
| **Anvilary GitHub** | [github.com/Anvilary](https://github.com/Anvilary) |
| **Odysseus GitHub** | [github.com/odysseus-dev](https://github.com/odysseus-dev) |

<sub>Software Architecture · AI Systems · Engineering Ownership · Independent Verification</sub>

---

<sub>Areas: Alexandre Teixeira · AlexandreTeixeira · AlexandreTeixeira.dev · 42porto · 42Porto · 42 Porto · 42Portugal · 42 Portugal · 42 Network · Escola 42 · Escola 42 Porto · 42 School · 42 Common Core · 42 Common-Core · Software Engineering · Software Engineer · Software Development · AI-Augmented Product Engineer · AI-Augmented Product Engineering · AI Systems Engineer · AI Systems Engineering · Product Engineering · Software Architecture · Software Architect · Monolith Decomposition · Modular Software Architecture · Software Modernization · Full-Stack Development · Full-Stack Engineering · Desktop Application Development · AI Agent Infrastructure · AI Agent Harnesses · Autonomous Coding Agents · AI Coding Agents · Agent Orchestration · Context Engineering · Model Context Protocol · MCP · MCP Server Development · LLM Integration · Developer Tooling · Open-Source Maintainership · Open Source · Application Security · Test Automation · Independent Verification · Regression Testing · Integration Testing · Systems Reliability · Systems Engineering · Systems Programming · Linux Systems Programming · Linux · Unix · C · C++ · Python · TypeScript · JavaScript · React · Next.js · FastAPI · Electron · Node.js · PostgreSQL · Redis · Docker · GitHub Actions · CI/CD · Local-First Software · Self-Hosted Infrastructure · Anvilary · Anvilary Tools · AnvilaryTools · Anvilary.Tools · Odysseus · RoadForge · CVForge · OdyTor · Workbench · Anvilary Workbench · Porto · Portugal</sub>
