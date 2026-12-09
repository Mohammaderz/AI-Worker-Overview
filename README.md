# AI-Worker

**Independent AI execution for verifiable software work.**

AI-Worker is an engineering project building a foundation for AI-assisted work that is independent of any single model or provider. Its first focus is software engineering: turn a request into a scoped change, validate the result, and deliver work that can be inspected and used.

[Architecture](docs/project/architecture.md) / [Engineering status](docs/project/status.md) / [Roadmap](docs/project/roadmap.md)

> **In development.** Infrastructure qualification is in progress. AI-Worker is not a released product or production service.

## Design principles

| Principle | Objective |
| --- | --- |
| Independence | Allow compatible models and providers to be replaced without redesigning the core. |
| Control | Keep permissions, external actions and spending within explicit authorization. |
| Evidence | Connect results to versioned artifacts, tests and independent review. |
| Efficiency | Compare eligible execution routes by quality, resources, time and total cost. |

![Conceptual AI-Worker workflow](docs/project/assets/workflow.svg)

The target design separates mission state and policy from execution adapters. Validation is independent of the model that proposes a change. Advanced routing and multi-agent coordination remain future engineering milestones.

## Engineering progress

| Milestone | Reported status |
| --- | --- |
| Secure foundation | Accepted internally |
| Reference execution infrastructure | Accepted internally, with recorded conditions |
| Model qualification | In progress |
| Routing and resource economics | Parked; operational acceptance pending |
| Multi-agent coordination | Not started |

The qualification program targets 17 selected model and model-family candidates. These are evaluation targets, not verified production integrations.

See [engineering status](docs/project/status.md) for current boundaries and the [roadmap](docs/project/roadmap.md) for the planned sequence.

## Availability

A reproducible public installation for the developing system has not been verified. This overview explains the engineering direction; it does not advertise an installation command, demo or release that is not available.

The software engineering experience is planned after all required infrastructure stages and supplementary acceptance checks are complete. Other specialist capabilities are later extensions, subject to qualification and authorization.

## Project boundaries

Public contribution and licensing arrangements have not been established. No commercial availability, performance superiority, guaranteed outcome or production-readiness claim is made.
