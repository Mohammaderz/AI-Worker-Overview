# Architecture

[Overview](../../README.md) / [Status](status.md) / [Roadmap](roadmap.md)

## Target design

![Conceptual AI-Worker workflow](assets/workflow.svg)

The intended architecture separates mission control, eligible execution routes and independent validation. The core retains ownership of policy, state, resources and acceptance decisions.

| Layer | Responsibility |
| --- | --- |
| Mission intake | Define the goal, scope, acceptance criteria and applicable permissions. |
| Independent core | Manage state, policy, evidence and resource constraints. |
| Capability registry and routing | Filter eligible routes before comparing quality, time and cost. |
| Execution adapters | Translate internal contracts to authorized local engines, APIs or tools. |
| Independent validation | Check actual artifacts, scope, relevant tests and evidence. |
| Delivery and recovery | Preserve valid work, expose limitations and support safe continuation. |

## Boundaries

- External services are replaceable execution routes, not owners of the core.
- Model identity, runtime identity and authorization remain separate.
- A simulated test does not establish live execution.
- A changed implementation does not automatically inherit earlier acceptance.
- A failed or unauthorized operation must stop safely or use an explicitly eligible route.

This is a target design, not a claim of complete implementation or verified production capability. See the [status summary](status.md) for current maturity.
