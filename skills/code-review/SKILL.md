---
name: code-review
description: Review a diff, pull request, or existing code path for regressions, architectural boundary violations, security vulnerabilities, scalability problems, and consequential test gaps.
---

# Code review

Review and report by default. Make code changes only when requested.

## Trace the behavior

- Establish the scope and intended behavior from the request, issue, and relevant contracts. For a change, compare with the intended base. Follow the normal entry points through the affected callers, concrete implementations, and downstream systems.
- Look for observable changes even in work described as a refactor or cleanup. Compare results and side effects on success, failure, retry, and cancellation where relevant. Check what existing clients, stored data, and other implementations rely on. When intent is unclear, describe the before and after behavior and ask whether the change was intended.
- Look for concrete risks along the path. Check authorization and sensitive data at trust boundaries, state consistency under concurrent or repeated operations, and work that grows with traffic or data volume.
- Use relevant project checks and existing CI results. Inspect what tests and coverage actually exercise, including whether a fake differs from the production behavior at issue. Run targeted checks when practical. For hardware-dependent paths, prefer simulation or fixtures and state what they leave unverified.

## Check architectural boundaries

- Use project architecture docs and nearby implementations to identify layer responsibilities and allowed dependency directions. Trace new dependencies and calls across those layers. Flag changes that bypass an established boundary or move a responsibility into the wrong layer. Account for documented exceptions and intentional architecture changes.
- For example, if an Android project isolates platform APIs in data sources, flag a ViewModel that calls an Android system service directly. Point to the project's established data-source and repository path, explain the impact of the dependency, and suggest routing the operation through that path.

## Report findings

Lead with actionable findings, highest impact first. Give each a file and line, the triggering conditions, the consequence, and a practical fix or verification step. Use the evidence to distinguish regressions from intentional changes and open questions. For a conditional scalability risk, name the workload assumption and the measurement that would resolve it. End with any material verification gaps. If there are no findings, say so and give the scope reviewed.
