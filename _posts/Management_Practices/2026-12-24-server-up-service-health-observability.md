---
layout: post
title: "The Server Is UP. But Is the Service Actually Working?"
description: "A payment-service example connecting technical monitoring to customer outcomes, actionable alerts and operational ownership."
date: 2026-12-24 00:00:00 +1000
categories: Management_Practices
tags: [ITIL, Observability, Service-Management, Operations, Monitoring, Engineering-Leadership]
---

A green infrastructure dashboard is not always a green business service.

Imagine a payment system whose application and database are running normally. The application responds to its health endpoint, yet some payments are delayed and the affected customers do not know when their transactions will complete.

Is the service healthy?

That question became more meaningful to me while studying ITIL. We need to monitor the value the service is meant to provide, not only the availability of the components that support it.

## Four checks to start with

| Check | Example signal | Why it matters |
| --- | --- | --- |
| Transactions | Completion time, successful payments, pending transaction age | Detect delayed or failed customer outcomes |
| Scheduled jobs | Last successful overnight batch, completion within the required window | Identify missing reconciliation or downstream processing |
| Application errors | Error rate, failure categories, abnormal change from baseline | Detect degradation requiring investigation |
| Time synchronisation | Clock offset against an approved time source | Preserve the reliability of event timestamps and correlation |

These are illustrative signals, not universal thresholds. The service owner and engineering team should set tolerances based on the business impact, transaction volume and service design.

## From component health to service health

```text
Infrastructure running
    + Application/API responds
    + Dependencies operate correctly
    + Business transaction completes within its intended time
    = Evidence of a healthy customer outcome
```

The layers answer different questions. An infrastructure metric may tell us whether a server is running; a synthetic transaction or business event may tell us whether the customer journey works. Neither makes the other unnecessary.

For example, in AWS, CloudWatch Synthetics can run scheduled scripts against endpoints or APIs to check representative interactions. Application metrics, logs and alarms can help identify errors or unusual delays. A synthetic payment test should use a permitted test path, avoid moving real money or creating duplicate transactions, and protect customer data.

## The ownership loop

Monitoring is only effective when an actionable observation leads to an accountable response.

1. **Spot it:** identify a service deviation using an agreed signal.
2. **Own it:** route it to an accountable team with severity, impact and useful context.
3. **Fix it:** investigate, mitigate or restore service through the approved incident procedure.
4. **Learn:** record recurring causes and improve monitoring or engineering controls.

An alert that goes to an unattended mailbox offers little value. Alerts should have owners, escalation paths, appropriate thresholds and a way to distinguish actionable issues from noise.

## A five-minute check is a starting point

A daily operational review may help establish shared awareness, especially for a predictable overnight batch. It is not sufficient on its own for a critical round-the-clock service. Timely automated monitoring, suitable on-call coverage and incident response should be designed around the service's risk and commitments.

A useful scorecard might include customer transaction success rate, processing latency, the age of pending work, batch completion, alert acknowledgement and restoration time. Measure success and latency with clear definitions, and avoid treating a single healthy metric as proof that the entire service works.

The real question for a delivery or engineering leader is: **can we detect and respond to a degraded customer outcome before it becomes a larger problem?**

## References

- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7528561663890067457/)
- [AWS: CloudWatch Synthetics canaries](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)

*The payment example is fictional. The checks illustrate a monitoring design approach, not measured production results.*
