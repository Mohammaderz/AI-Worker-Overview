<h1 align="center">Architecture</h1>

<p align="center"><a href="../../README.md">Overview</a> &nbsp;·&nbsp; <a href="status.md">Progress</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

<p align="center"><strong>One control layer. Interchangeable execution routes.</strong></p>

The target design separates task ownership from task execution. A model or provider performs authorized work; the core retains state, policy, budget and acceptance decisions.

<p align="center"><img src="assets/workflow.svg" width="480" alt="Conceptual architecture linking an independent core with eligible local AI, cloud AI and agents or tools, followed by independent validation."></p>

<h2 align="center">Responsibilities</h2>

| Component | Purpose |
| --- | --- |
| Task intake | Define the goal, scope and acceptance criteria. |
| Core | Retain state, permissions, resource limits and evidence. |
| Capability registry and routing | Check eligibility before comparing quality, time and total cost. |
| Execution adapters | Connect authorized models, agents and tools without binding the core to a single provider. |
| Independent validation | Check actual artifacts, scope, relevant tests and evidence. |
| Delivery and recovery | Deliver checked results, report unresolved issues and preserve valid progress. |

<h2 align="center">Non-negotiable boundaries</h2>

- Adapters cannot grant themselves permission.
- Model identity, runtime identity and authorization remain distinct.
- Ineligible routes cannot be selected simply because they are cheaper or faster.
- Failed checks trigger bounded correction or a safe stop, not an unconditional success.
- Simulated results do not establish live execution; changed implementations do not automatically inherit earlier acceptance.

This is the target architecture, not a claim that the full platform is implemented.

<p align="center"><a href="status.md">See current engineering progress</a></p>
