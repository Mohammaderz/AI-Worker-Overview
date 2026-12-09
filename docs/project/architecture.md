<h1 align="center">Architecture</h1>

<p align="center"><strong>One control layer. Interchangeable execution routes.</strong></p>

<p align="center"><a href="../../README.md">Overview</a> &nbsp;·&nbsp; <a href="status.md">Progress</a> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

<p align="center">The target architecture separates task ownership from task execution. Models and agents perform authorized work; the core retains state, policy, budget and acceptance decisions.</p>

<p align="center"><img src="assets/workflow.svg" width="480" alt="Conceptual architecture: an independent core selects eligible AI routes, followed by independent validation."></p>

<h2 align="center">How the components fit together</h2>

<h3 align="center">01 · Task intake</h3>

<p align="center">Define the goal, scope and acceptance criteria.</p>

<h3 align="center">02 · Independent core</h3>

<p align="center">Retain task state, permissions, resource limits and evidence.</p>

<h3 align="center">03 · Capability registry and routing</h3>

<p align="center">Check eligibility before comparing execution routes by quality, time and cost.</p>

<h3 align="center">04 · Execution adapters</h3>

<p align="center">Connect authorized models, agents and tools without binding the core to a single provider.</p>

<h3 align="center">05 · Independent validation</h3>

<p align="center">Check actual artifacts, scope, relevant tests and evidence.</p>

<h3 align="center">06 · Delivery and recovery</h3>

<p align="center">Deliver checked work, report unresolved issues and preserve valid progress.</p>

---

<h2 align="center">Trust boundaries</h2>

<p align="center"><strong>Authorization</strong><br>Adapters cannot grant themselves permission.</p>

<p align="center"><strong>Identity</strong><br>Model identity, runtime identity and authorization remain distinct.</p>

<p align="center"><strong>Eligibility</strong><br>Ineligible routes cannot be selected simply because they are cheaper or faster.</p>

<p align="center"><strong>Correction</strong><br>Failed checks trigger bounded revision or a safe stop, not an unconditional success.</p>

<p align="center"><strong>Evidence</strong><br>Simulated results do not establish live execution. Changed implementations do not automatically inherit earlier acceptance.</p>

<p align="center"><sub>This describes the target architecture, not a claim that the full platform is implemented.</sub></p>

<p align="center"><a href="status.md">See current engineering progress</a></p>
