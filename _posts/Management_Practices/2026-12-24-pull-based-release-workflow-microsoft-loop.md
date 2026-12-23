---
layout: post
title: "Stop Chasing Tasks: A Pull-Based Software Release Workflow with Microsoft Loop"
description: "A practical release run sheet that puts execution ownership with teams while keeping dependencies, governance and flow visible."
date: 2026-12-24 00:00:00 +1000
categories: Management_Practices
tags: [Agile, Release-Management, Microsoft-Loop, Value-Streams, Engineering-Leadership]
---

A release manager should not have to chase every person to find out whether the next step can begin.

I introduced Microsoft Loop in a team to support a different way of coordinating software releases: a shared run sheet with sequential activities, named owners and clear completion criteria. Instead of making the delivery manager the central relay for every handover, team members could see when their work was ready to pick up.

The tool was useful, but the operating model mattered more.

## What problem does it solve?

Consider an illustrative enterprise release involving application deployment, integration verification, business validation and operational handover. Each participant may be doing their own work well, but the release can still slow down if every handover requires another message, meeting or manual status check.

In a push-based coordination pattern, a delivery manager repeatedly checks progress and tells the next owner to begin. In a pull-based pattern, the next owner can see that prerequisites have been satisfied and take responsibility for the next eligible activity.

```text
Push:   Owner A -> Coordinator -> Owner B -> Coordinator -> Owner C

Pull:   A completes -> Shared run sheet shows readiness -> B pulls next activity
```

This does not mean abandoning coordination. It means making coordination information available to the people who need it.

## A practical run sheet

| Activity | Owner | Entry criteria | Completion evidence | State |
| --- | --- | --- | --- | --- |
| Confirm release readiness | Release lead | Required reviews complete | Recorded go/no-go decision | Ready |
| Deploy approved change | Deployment engineer | Go decision and approved change | Deployment result and version | Waiting |
| Validate integration | Integration tester | Deployment verified | Smoke-test results | Waiting |
| Validate business outcome | Business representative | Technical verification complete | Business acceptance evidence | Waiting |
| Confirm operational handover | Service owner | Required checks complete | Handover and monitoring confirmed | Waiting |

This is an illustrative template; real releases may have parallel activities, different responsibilities and mandatory approval gates.

The team should agree on explicit states such as Waiting, Ready, In Progress, Blocked and Complete. A completed predecessor makes the following activity eligible only when all its dependencies and entry conditions are satisfied. A named owner still has to claim the work, and the completion evidence must be recorded.

Microsoft Loop can provide an editable shared table that participants can update together. It is not, by itself, a workflow engine, change approval system or automated release orchestrator.

## What happens to the delivery manager?

The role shifts from manually driving every step to enabling execution:

- Make dependencies, ownership and readiness criteria clear before deployment.
- Observe blocked activities and how long work waits between handovers.
- Help resolve exceptions and escalate risks that the team cannot remove.
- Preserve the organisation's change, segregation-of-duties, approval and audit requirements.
- Facilitate the go/no-go and rollback decisions within the agreed authority model.

Use the organisation's authorised system of record for mandatory approvals, incident management and audit evidence. A collaboration table can link to those records rather than replace them.

## How do we know it is helping?

I would start with three simple measures:

| Measure | What it tells us |
| --- | --- |
| Handover waiting time | How much time passes between one activity being ready and the next beginning? |
| Blocked activity age | Which dependency or decision is delaying the release? |
| Successful, supportable release | Did the change deliver the intended outcome without unacceptable operational impact? |

These are proposed measures, not measured benefits from my original example. The objective is less coordination overhead and better accountability, not more tasks completed or more updates entered in a tool.

A pull-based workflow does not remove all dependencies. It makes them visible and helps the team act within agreed guardrails.

**My takeaway:** build a delivery system that enables teams to execute, rather than a system that depends on a manager to drive every step.

## References

- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7540575954809749504/)
- [Microsoft Support: Get started with Microsoft Loop](https://support.microsoft.com/en-au/loop/get-started-with-microsoft-loop)

*Expanded from my LinkedIn reflection; the process example is illustrative and contains no employer-specific information.*
