---
layout: post
title: "When 66.7% Capacity Still Leaves a Story Blocked"
description: "A fictional Three Amigos example shows why capacity averages do not replace dependency checks or Kanban flow evidence."
date:   2026-12-13 03:00:00 +1000
categories: Management_Practices
---

I explored whether a geometric mean could make Agile capacity planning more sensitive to a missing capability. The idea was mathematically tidy, but it risked making a simple planning conversation harder than it needed to be. A better lesson emerged: **show the dependency that blocks the work, then use the right evidence for the decision.**

This is a fictional example, not a report of a team or production project.

## A healthy average can hide a blocked hand-off

Imagine a team preparing a fictional claim-status change. Its agreed local workflow requires business clarification and acceptance examples before the item can pass refinement. In this example, a business analyst (BA), developer and tester provide the Three Amigos perspectives.

For this one planning exercise, suppose each role’s availability is expressed as a simple percentage of its planned contribution:

| Perspective | Available for this work |
| --- | ---: |
| Business analysis | 0% |
| Development | 100% |
| Testing / quality | 100% |

The arithmetic mean is `(0 + 100 + 100) / 3 = 66.7%`. That summary looks active, but the ticket still cannot pass the team’s agreed refinement gate if the required business clarification has no authorised substitute.

The geometric mean is `∛(0 × 100 × 100) = 0%`. This is a valid calculation for the chosen inputs, and it makes the zero visible. It is **not** a universally correct Agile capacity or velocity formula. These percentages are a capability-coverage illustration, not interchangeable quantities of productive output. The result depends on what was measured and why.

Geometric mean is also not geometric progression. A progression is a sequence in which each term is multiplied by a common ratio; it is a different mathematical idea.

![Static alternative: In a fictional workflow, the story waits at refinement while BA coverage is zero; an authorised substitute or another ready item can restore flow. The arithmetic mean is 66.7%, while the geometric mean is 0%, and neither is measured throughput.]({{ '/assets/images/dependency-aware-agile-capacity-three-amigos/three-amigos-capacity-flow.svg' | relative_url }})

### Animated view

The short animation below shows the ticket reaching a local refinement gate, waiting for missing capability coverage, then either receiving a suitable substitute or giving way to alternate ready work. It uses a generic board design and fictional work; it is not a Jira screenshot.

![Animated fictional Kanban flow: a ticket is blocked at refinement with BA availability at 0%, then flow resumes through authorised capability coverage or alternative ready work. The static SVG above provides the same information without motion.]({{ '/assets/images/dependency-aware-agile-capacity-three-amigos/dependency-aware-kanban.gif' | relative_url }})

## What the Three Amigos conversation contributes

The Three Amigos is a useful way to bring business, development and quality perspectives together around the problem, solution and evidence that would show the change works. It does not mean every team must have exactly three people or assign the perspectives to fixed job titles. The [Agile Alliance glossary](https://agilealliance.org/glossary/three-amigos/) describes the perspectives; the [Scrum Guide](https://scrumguides.org/scrum-guide.html) does not prescribe a Three Amigos meeting or a mandatory BA role.

In the fictional case, the question is not “What is our average capacity?” It is: **what information or decision is missing, who can provide it, and what work is safe to pull while we wait?**

| Option | When it helps | Check before using it |
| --- | --- | --- |
| Find a suitable substitute | The person has the needed domain context and decision authority | Confirm ownership and acceptance criteria; do not transfer authority by assumption |
| Pull another ready item | Work can proceed without the blocked dependency | Respect ordering, WIP limits, value and the team’s workflow policy |
| Keep the item waiting visibly | No safe substitute or independent work is available | Record the blocker, owner and next check; do not disguise waiting as progress |

The Three Amigos conversation can make the dependency explicit before work is committed. In Scrum, refinement helps make Product Backlog items smaller and more precise; the [Scrum Guide](https://scrumguides.org/scrum-guide.html) describes refinement as ongoing work, rather than requiring a particular ceremony or role mix.

## Capacity is not throughput

An availability estimate can help a team discuss constraints, but a mean of role percentages does not tell us how many items the team will finish. Nor does the geometric mean automatically model a bottleneck. Real flow depends on the work, policies, queues, variation, dependencies and the system in which the team operates.

For a Kanban system, the [May 2025 Kanban Guide](https://kanbanguides.org/the-kanban-guide/2025.5/pdf/kanban-guide.v2025.5.en.pdf) defines a minimum set of flow metrics: work in progress (WIP), throughput, work-item age and cycle time. Throughput is the exact count of work items finished per unit of time. Those measures, interpreted with the team’s workflow and historical data, give a more defensible view of observed delivery than relabelling a capacity average as velocity.

### A practical planning check

1. Name the item and the next explicit workflow gate.
2. List the information, decision or capability needed to pass it.
3. Check whether an authorised, competent substitute is available.
4. If not, look for ready work that can proceed without violating order or policy.
5. Make the blocked item, owner and next check visible; compare actual flow with historical evidence.

The calculation I verified is only the arithmetic and geometric mean for the fictional inputs above. I did not measure a real team, forecast its delivery, validate a capacity model or test a Jira configuration. The diagram is an explanatory example, not an operational board.

## The takeaway

An average can start a conversation, but it cannot resolve a dependency. I would use the Three Amigos perspectives to clarify the gate, choose a safe way to maintain flow, and use observed flow measures to discuss delivery. The leadership decision is about capability coverage and work sequencing—not finding one magic percentage.

### Sources and scope

- [Agile Alliance: Three Amigos](https://agilealliance.org/glossary/three-amigos/)
- [The Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [The Kanban Guide, May 2025](https://kanbanguides.org/the-kanban-guide/2025.5/pdf/kanban-guide.v2025.5.en.pdf)
- [NIST: Geometric Mean](https://www.itl.nist.gov/div898/software/dataplot/refman2/auxillar/geommean.htm)

This article is a learning reflection and mathematical illustration. It does not claim hands-on implementation of this model in a production team.
