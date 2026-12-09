<h1 align="center">Architecture</h1>

<p align="center"><a href="../../README.md">Overview</a> · <a href="status.md">Progress</a> · <a href="roadmap.md">Roadmap</a></p>

AI-Worker is designed to retain control of the task, permissions, resources and evidence while interchangeable execution routes perform the work.

<p align="center"><img src="assets/workflow.svg" width="440" alt="Proposed four-step workflow with independent verification and bounded correction."></p>

<h2 align="center">Target components</h2>

| Component | Responsibility |
| --- | --- |
| Task intake | Define the goal, scope and acceptance criteria. |
| Independent core | Manage state, authorization, evidence and resource limits. |
| Routing | Compare only eligible routes by quality, time and cost. |
| Execution adapters | Connect authorized models, agents and tools. |
| Validation | Independently review artifacts, relevant tests and evidence. |
| Delivery and recovery | Deliver checked work, report unresolved issues and preserve valid progress. |

<h2 align="center">Execution boundaries</h2>

- The core retains control of authorization; adapters cannot grant themselves permission.
- Model identity, runtime identity and authorization remain distinct.
- Ineligible routes cannot be selected simply because they are cheaper or faster.
- Failed checks trigger bounded correction or a safe stop, not an unconditional success.
- Simulated results do not establish live execution; changes do not automatically inherit earlier acceptance.

This describes the target architecture, not a claim of complete implementation. See [engineering progress](status.md) for the current boundaries.
