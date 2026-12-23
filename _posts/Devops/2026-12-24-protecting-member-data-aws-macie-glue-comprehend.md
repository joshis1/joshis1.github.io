---
layout: post
title: "Protecting Members' Confidential Information: Designing a Reusable AWS Data-Minimisation Workflow"
description: "A financial-services architecture example using Amazon Macie for discovery, AWS Glue for structured transformations and Amazon Comprehend for supported text redaction."
date: 2026-12-24 00:00:00 +1000
categories: DevOps
tags: [AWS, Data-Privacy, Macie, Glue, Comprehend, Financial-Services, Superannuation]
---

While studying for AWS Cloud Practitioner, Amazon Macie made me think about a recurring financial-services problem: teams need data to deliver valuable outcomes, but they do not necessarily need every piece of personal information contained in the source system.

An insurance claims analytics team, for example, might need claim status, processing duration and broad claim categories. It may have no need for member names, contact details or bank account information.

Rather than repeatedly solving this problem independently, could an organisation establish a reusable data-minimisation workflow?

## Start with the business purpose

The first decision is not which AWS service to use. It is what information is necessary for the agreed outcome.

| Example field | Analytics requirement | Possible treatment |
| --- | --- | --- |
| Member name | Not required | Exclude |
| Phone number | Not required | Exclude |
| Claim status | Required | Retain approved categories |
| Processing duration | Required | Calculate and retain |
| Claim reference | May be required for approved joins | Use a governed pseudonymous identifier if justified |
| Free-text case notes | Usually not needed in this example | Exclude; redact supported text only if necessary |

This is a fictional claims scenario, not a production architecture or a description of an actual fund.

## Separate discovery, transformation and publication

```text
Restricted source data in S3
    |
    +--> Macie: discover sensitive information and review findings
    |
    +--> Glue: select approved structured fields and transform data
    |       |
    |       +--> Comprehend: optional text redaction for approved use cases
    |
    v
Restricted quality and privacy validation
    |
    v
Approved curated dataset -> authorised analytics consumers
```

The components serve different purposes.

- **Amazon Macie** analyses supported S3 objects to discover categories of sensitive data and produces findings for investigation. It does not automatically remove those values or guarantee that every sensitive field has been discovered.
- **AWS Glue** can select approved columns, drop fields, derive durations and transform a structured dataset. An explicit allow-list of necessary fields is safer than assuming a deny-list will anticipate every future schema change.
- **Amazon Comprehend** can detect PII in supported English or Spanish text; its asynchronous PII analysis jobs can produce redacted output. It is relevant when genuinely necessary free-text data cannot simply be excluded. Detection has limitations and must be tested.

Macie findings can inform classification and rule design. The diagram is one conceptual architecture, not an automatic native pipeline between the services.

## Build privacy and engineering guardrails into the workflow

A reusable capability needs more than a transformation job:

1. Agree the purpose, data classification, permitted fields, authorised consumers and retention policy with the appropriate business, data and privacy owners.
2. Separate restricted raw data from curated outputs. Use least-privilege IAM, encryption and appropriate logging; prevent access to raw or intermediate data by unauthorised consumers.
3. Define repeatable checks for approved schemas, null handling, unexpected fields, redaction accuracy and the possibility of re-identification through combinations of attributes.
4. Fail closed if checks fail. Quarantine the output and investigate rather than publishing it automatically.
5. Maintain traceable rule versions, test results and approval decisions; review the controls when the data or use case changes.

Pseudonymisation is not necessarily anonymisation, and a dataset without names may still identify individuals. Technical controls do not establish regulatory compliance on their own. Applicable obligations and purposes must be assessed by qualified organisational owners.

## What would success look like?

I would measure whether the approved dataset supports the business analysis, whether unauthorised fields are excluded in tests, and whether consumers can obtain approved data without repeating the same classification and transformation work.

These are proposed measures, not claims about achieved results. Discovery coverage and redaction quality must also be monitored; lack of a Macie finding is not proof of absence of sensitive information.

**My takeaway:** treat privacy-preserving data delivery as a repeatable engineering capability, with business purpose and privacy controls built into the process.

## References

- [Original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7523919341155667968/)
- [AWS: Discovering sensitive data with Amazon Macie](https://docs.aws.amazon.com/macie/latest/user/data-classification.html)
- [AWS: Managed AWS Glue transforms](https://docs.aws.amazon.com/glue/latest/dg/edit-jobs-transforms.html)
- [AWS: Personally identifiable information in Amazon Comprehend](https://docs.aws.amazon.com/comprehend/latest/dg/pii.html)

*Independent educational design example; not a tested production implementation or legal advice.*
