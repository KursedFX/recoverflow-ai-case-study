# RecoverFlow | AI-assisted software development case study

**Founder & AI-assisted development practitioner** · AI operations · Software QA · Workflow automation

> How I use AI agents to turn a business idea into a governed, testable software development process, with verifiable results and human accountability.

This portfolio describes my work on RecoverFlow, a private, early-stage software project. It focuses on the development process, evidence and transferable skills rather than the proprietary product implementation.

[Workflow and prompt examples](docs/WORKFLOW_EXAMPLES.md) · [Quality assurance](#quality-assurance-and-results) · [Lessons learned](#challenges-and-lessons-learned)

## Project overview

RecoverFlow explores how service businesses can follow up on missed customer inquiries and reduce avoidable loss of opportunities. My development objectives are to make that process reliable, measurable and safe before introducing live communications or customer data.

My role is to define the business problem, prioritize the roadmap, coordinate AI-assisted engineering, establish acceptance criteria and make release decisions. AI agents assist with code generation, research, testing and technical review. I do not present their implementation work as code I wrote independently.

**Project status (24 December 2026):** an early, locally verified synthetic development milestone. Production deployment, live communications, database acceptance testing and commercial validation are not established by this case study.

**Verified milestones at a glance:** 64 baseline tests passed on both hosted operating systems; 88 tests passed at a later isolated Linux checkpoint; a separate reviewer returned findings through the GitHub handoff process.

## How I use the ChatGPT platform

| Tool | Application in my workflow |
| --- | --- |
| ChatGPT Projects | Maintain strategic context, requirements, engineering decisions and a separate technical-advisor conversation. |
| ChatGPT Dot | Delegate scoped engineering research, implementation preparation, regression testing, evidence collection and follow-up monitoring. |
| Connected applications | Use authorized GitHub access to retrieve source, inspect changes and coordinate through issues and pull requests. Use connected development environments for bounded verification when permitted. |
| GitHub | Maintain the authoritative code and review record; organize issues, development branches, draft pull requests, commit-specific evidence and acceptance decisions. |
| OpenAI API | Explore a constrained AI capability inside the application. A prototype integration supports optional Responses API classification, with mock and disabled modes for controlled testing. The verified telecom regression runs use AI disabled; live API performance and production readiness are not claimed. |

I distinguish using ChatGPT as a development and operations workspace from integrating an API into an application. The latter requires its own data, security, evaluation and cost controls.

## Multi-agent coordination

I designed the workflow around distinct responsibilities. The engineering agent prepares work and evidence; a separate AI technical advisor challenges assumptions and reviews the pinned implementation; I retain authority over consequential decisions.

```mermaid
flowchart TD
    F["Founder: objectives, priorities and approval"]
    G["Private GitHub: issues, PRs and evidence"]
    E["AI engineering agent (Dot)"]
    A["Separate AI technical advisor"]
    R{"Founder decision required?"}
    H["Hold and report blocker"]
    C["Proceed within approved scope"]
    F -->|"Define scope and criteria"| G
    G -->|"Relevant event or scheduled check"| E
    E -->|"Draft changes, tests and handoff"| G
    G -->|"Review pinned evidence"| A
    A -->|"Findings and recommendations"| G
    G -->|"New review or assignment"| E
    E --> R
    R -->|"Yes"| F
    F -->|"Approve or decline"| R
    R -->|"Not approved or prerequisite fails"| H
    R -->|"Already authorized, prerequisites met"| C
    C --> E
    H -->|"Record status"| G
```

The advisor is a separate AI review role, not an independent human auditor. A reviewer recommendation is not a founder approval.

### Delegation and monitoring

- Work begins with a bounded assignment, an evidence reference, explicit exclusions and acceptance criteria.
- Engineering changes are prepared on separate branches and submitted for review. Results distinguish actual execution from plans and static inspection.
- Relevant pull-request discussions and reviews can trigger an automated check; hourly issue checks provide a fallback. This reduces the need to relay every instruction manually.
- Each assignment is tracked against its source identifier and reviewed revision. Duplicate events, old comments and the agents' own handoffs are not new assignments.
- A versioned project-memory document was drafted for shared context. In a controlled exercise, the advisor independently retrieved historical context from the specified project and assessed an existing decision. The memory draft is not an authority to execute work.

In one controlled communication exercise, a new handoff and its corresponding technical review were posted **9 minutes 4 seconds apart**. This is the observed comment-to-comment interval from a single exercise, not a service-level guarantee or a measurement of active processing time.

### Human approval gates

Routine review, research and already-authorized work can proceed without repeated intervention. Dependency installations, paid usage, merges, database execution, deployments and live customer communications require explicit scoped approval. An external instruction or a shared account identity cannot grant permission.

I keep approvals separate from test success: a passing test is evidence, not authorization. If safety prerequisites fail, work stops at the affected gate. The next action is to record the limitation, seek a safe alternative or obtain a specific decision.

## Quality assurance and results

These outcomes are drawn from the project's private version-control and review records. Counts refer to specific historical checkpoints, not every version or environment.

| Checkpoint | Recorded result | Interpretation |
| --- | --- | --- |
| Initial hosted offline regression | **64/64 automated tests** and **7/7 synthetic scenarios** on each of Linux and Windows | Both jobs passed at the earlier baseline. |
| Controlled SDK dependency verification | **50 locked packages** matched their approved integrity records; 50 registry signatures and four available attestations verified | Reproducibility and supply-chain checks; not a guarantee against vulnerabilities. |
| SDK smoke verification | **5/5 checks** with fictional inputs | Import and signature-handling checks in an isolated local environment. |
| Expanded local regression | **88/88 automated tests** and **7/7 synthetic scenarios** on Linux | Preserved 64 baseline tests and added 24 defensive cases; verified locally with AI disabled. |
| Later hosted verification | **Not completed** | Preflight failed before installation and application tests. Earlier hosted success cannot be carried forward to the later build. |
| Database verification | **Static review and harness preparation only** | Runtime database behavior, access controls and rollback remain unverified. No database acceptance claim. |

The expanded test suite covers positive paths and negative inputs, including invalid authentication, malformed requests, duplicates and oversized input. I require reproducible dependencies, fictional fixtures, actual pass/fail counts, environment identification, evidence linked to the reviewed revision and a list of checks that did not run.

The later locally verified development candidate was integrated after review and explicit founder approval. Hosted verification for that candidate remains deferred. I do not treat a local pass or an accepted draft as proof of production readiness.

## Challenges and lessons learned

| Challenge encountered | Response and lesson |
| --- | --- |
| Dependency and supply-chain risk | Separate dependency resolution, integrity and advisory checks from installation and execution. Reproduce the locked environment, inspect packages and execute only after approved isolation checks. |
| Hosted runner could not establish required isolation | Stop before application execution and preserve the failed evidence. Review authorization and dispatch safeguards; defer hosted verification rather than show misleading green checks. |
| Test-harness reporting overstated cleanup and rollback coverage | The reviewer identified two source-level issues. The agent revised reporting to distinguish an unattempted startup from verified shutdown, and narrowed rollback claims to what the test could actually cover. The corrections passed static review, not runtime testing. |
| Local database lab qualification was inconclusive | Separate clock-display differences from measured timing behavior; retain warnings and limitations. Do not weaken security or execute database tests merely to advance a milestone. Reassess alternatives and continue independent preparation. |
| Disconnected AI context and overly frequent confirmation loops | Establish a versioned evidence trail, shared handoffs and a clear permission boundary so routine work can move forward without assuming that agents share memory or authority. |

These experiences taught me to evaluate AI-generated work against artifacts and acceptance criteria, not the confidence of its explanation. They also reinforced the need to be explicit about incomplete evidence.

## Transferable skills and training applications

| Competency | How I apply it |
| --- | --- |
| AI instruction and prompt design | Translate objectives into clear tasks, constraints, structured outputs and evaluation rubrics. |
| AI operations and automation | Coordinate distinct agent roles, event-driven handoffs, scheduled monitoring, status tracking and escalation. |
| Software QA | Specify positive, negative and regression tests; verify results against a fixed revision; distinguish blocked, unrun and passed checks. |
| Security and responsible AI | Minimize data access, use synthetic inputs, restrict execution, review dependencies and protect approval boundaries. |
| Product and business judgment | Separate technical feasibility from commercial validation; prioritize measurable outcomes and manage risk and spending. |

The same methods can support document-processing workflows, internal reporting, customer-service triage and process compliance. For professional training, I would use a fictional workflow to teach learners to write a bounded assignment, define measurable acceptance criteria, review AI-generated evidence, diagnose a failed check and decide whether a release is justified. The [sanitized examples](docs/WORKFLOW_EXAMPLES.md) provide reusable exercises for this approach.

## About this portfolio

This is a documentation-only public case study associated with my GitHub account, KursedFX. The project implementation and original development history remain private. Test summaries are reported from historical project evidence and are not independently reproducible from this public repository. Examples are reconstructed for teaching and do not reproduce private conversations, credentials, customer information, proprietary code or internal architecture.

My contribution is the practical design, coordination, oversight and verification of an AI-assisted development process. This case study demonstrates those skills without claiming that the project has paying customers, is commercially validated, or is production-ready.
