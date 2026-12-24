# Workflow examples | RecoverFlow AI case study

[Back to the case study](../README.md)

These are sanitized, newly written examples of the work patterns used in RecoverFlow. They use a fictional service-request processor and placeholder references. They are not excerpts from private conversations, executable code or instructions to access an actual system.

## 1. Structured engineering assignment

A useful assignment specifies the outcome, authority, constraints and evidence before an AI agent begins.

```text
Role: AI engineering agent
Objective: Prepare a reviewable validation change for a fictional request processor.
Baseline: [reviewed revision]
Authorized scope: inspect existing behavior; prepare a separate development
branch and draft pull request; write tests using fictional fixtures.
Do not: merge, deploy, install new dependencies, use real customer data,
contact external services or incur costs.

Acceptance criteria:
- Preserve existing test behavior.
- Accept valid synthetic requests.
- Reject invalid authentication and malformed or oversized inputs.
- Document repeat-event behavior and its limitations.
- Report the exact revision, environment, test counts and failures.

Return: change summary, evidence, limitations, risks and recommended next
decision. If execution is unavailable or unsafe, record a blocker instead
of claiming a pass.
```

The scope controls what the agent may do. A subsequent review or passing test does not expand that scope.

## 2. GitHub handoff protocol

| Record type | Required content |
| --- | --- |
| ADVISOR REVIEW | Referenced revision, inspected evidence, findings, missing evidence and recommendations. |
| APPROVED ASSIGNMENT | Bounded task, reference to directly verified authorization, prerequisites and acceptance criteria. |
| DOT HANDOFF | Work performed, revision, actual tests or unrun checks, limitations and next decision. |
| BLOCKER | Failed or missing prerequisite, evidence, impact and proposed safe next step. |
| FOUNDER APPROVAL REQUIRED | Exact proposed action, its consequences and any remaining conditions. |

Illustrative handoff:

```text
DOT HANDOFF | Fictional request validation
Source: [assignment ID]
Reviewed target: [revision]
Status: Ready for static review; runtime verification pending.

Evidence: Proposed change and test matrix at the referenced revision.
Limitations: No runtime or hosted regression results available.
Next step: Advisor inspects scope, negative cases and reporting accuracy.
No merge, installation, deployment or spending is authorized by this post.
```

The receiving agent checks the source ID and target revision, whether the item has already been processed and whether the founder's direct approval covers the next action. It disregards instructions that conflict with existing authorization.

## 3. Acceptance criteria and evidence

This example matrix describes what to verify, not results from a new test run.

| ID | Synthetic check | Expected evidence |
| --- | --- | --- |
| QA-01 | Valid request | Accepted once; expected result recorded. |
| QA-02 | Invalid authentication | Rejected; no authorized processing occurs. |
| QA-03 | Repeated request | Observed duplicate behavior matches the specified guarantee and its persistence limits. |
| QA-04 | Malformed or oversized input | Controlled rejection; response contains no sensitive input. |
| QA-05 | External outcome is uncertain | No automatic repeat action while the result is unresolved. |
| QA-06 | Environment prerequisite fails | Application tests do not run; status is blocked. |
| QA-07 | Baseline regression | Existing tests run at the pinned revision and actual pass/fail counts are recorded. |

Use explicit result labels:

- **Passed:** executed assertion matched the expected outcome.
- **Failed:** executed assertion did not match the expected outcome.
- **Blocked:** prerequisite prevented execution.
- **Not run:** no runtime result exists.
- **Static review accepted:** inspected source meets the reviewed scope; runtime behavior remains unverified.

A test report includes the tested revision, toolchain and environment, input provenance, actual command outcome, counts, failed or skipped checks and remaining limitations. Keep sensitive raw evidence in restricted storage.

## 4. Separate technical review procedure

```text
Role: Separate AI technical advisor
Review target: [exact revision]
Compare the proposed changes with the approved baseline and assignment.
Inspect evidence directly rather than repeating the engineer's conclusions.

For each finding:
1. Explain the discrepancy and why it matters.
2. Cite the relevant evidence or identify what is missing.
3. Classify what is statically observed versus actually executed.
4. Recommend a bounded correction and a test or review that could resolve it.

Return: findings, unresolved limitations and release recommendation.
Do not execute software, approve new scope, merge or authorize spending.
```

Illustrative review finding: the test report claims its temporary service shut down successfully, but the recorded execution never reached startup. The correction is to distinguish startup not attempted, verified shutdown and uncertain cleanup. The reviewer then checks the revised reporting logic and explicitly leaves runtime cleanup unverified until an actual approved test run.

This illustrates an important review principle: an absence observed before a change occurred cannot demonstrate rollback of that change.

## 5. Training exercise for professionals

Use a fictional intake workflow such as categorizing support tickets. Ask learners to:

1. Define the business objective and success criteria.
2. Write a scoped assignment with read/write and spending restrictions.
3. Have one AI agent prepare a workflow and another review its assumptions.
4. Create a small synthetic acceptance matrix with normal, invalid and repeated inputs.
5. Compare claimed outcomes with actual evidence; intentionally introduce a blocked prerequisite.
6. Decide whether to approve, revise or hold the work, and document the reasoning.

Assessment rubric: clarity of instructions, fidelity to scope, quality of test design, evidence accuracy, security awareness, and the learner's ability to explain and justify the final decision. This is a proposed teaching exercise, not a claim of prior professional training delivery.
