---
layout: post
title: "Microsoft 365 SLA: Understanding Utility, Warranty and Service Reliability"
description: "An ITIL learning example using monthly availability, service credits and the distinction between contractual commitments and customer outcomes."
date: 2026-12-24 00:00:00 +1000
categories: Management_Practices
tags: [ITIL, SLA, SLO, SLI, Service-Management, Microsoft-365, Reliability]
---

While studying ITIL Foundation (Version 5), I found Microsoft's online services SLA a useful way to connect service-management theory to a practical business agreement.

If an organisation relies on Exchange Online for business email, having email functionality is only part of the value. It also needs that functionality to be available and reliable when its people depend on it.

## Utility and warranty

| Concept | Question | Email example |
| --- | --- | --- |
| Utility | Does the service do what the customer needs? | Users can send, receive and manage email |
| Warranty | Can the customer rely on the service under agreed conditions? | Defined availability, performance and other service commitments |

Availability is one aspect of warranty, not its entire meaning. Utility and warranty together help explain why a feature may exist but still fail to provide the expected value.

## What does 99.9% availability mean?

For a simplified time-based calculation, a 30-day month contains 43,200 minutes.

```text
Illustrative downtime = minutes in period x (1 - target availability)
                       = 43,200 x (1 - 0.999)
                       = 43.2 minutes
```

| Illustrative availability target | Equivalent time unavailable in a 30-day month |
| --- | --- |
| 99.9% | 43 minutes 12 seconds |
| 99% | 7 hours 12 minutes |
| 95% | 36 hours |

This is a mathematical illustration, not a promise that an actual SLA permits that exact amount of outage. Contracts may measure availability using affected-user minutes, specific service definitions, exclusions or other methods.

## Service credits and business impact

My original LinkedIn learning note recorded a tiered service-credit example for Exchange Online: below 99.9% (25%), below 99% (50%) and below 95% (100%).

I retain those figures here as the example from that original learning note, not as a verified statement of the current contractual terms. Microsoft's licensing site provides current and archived SLA documents; the latest service-specific credit table was not independently confirmed for this article. Check the applicable agreement, service definition, eligibility, claim process, exclusions and calculation basis before using any figure commercially.

A service credit is a contractual remedy, not a measure of full business impact. A short outage might cause a disproportionate disruption if it occurs at an important business deadline.

## Connecting SLA, SLO and SLI

| Term | Purpose | Illustrative example |
| --- | --- | --- |
| SLI (service level indicator) | Measure observed behaviour | Proportion of eligible email operations that succeed |
| SLO (service level objective) | Define a target for the indicator | Internal monthly success target of 99.95% |
| SLA (service level agreement) | Establish contractual service commitments and applicable remedies | Availability commitment defined by the agreed contract |

The SLO in the example is hypothetical, not a Microsoft commitment. The organisation might use a more demanding internal objective than the contractual threshold and monitor it using appropriate evidence.

A technology leader should ask what matters to the business, how the indicator is measured, when action is triggered, and who is accountable when the service falls short.

**My takeaway:** an SLA makes part of warranty measurable, but the goal is reliable value delivery, not simply staying above a contractual threshold.

## References

- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7530073420240453632/)
- [Microsoft Licensing: Service Level Agreements for Online Services](https://www.microsoft.com/licensing/docs/view/service-level-agreements-sla-for-online-services)

*Personal educational reflection. The calculations are simplified and the recorded credit example is not contractual advice.*
