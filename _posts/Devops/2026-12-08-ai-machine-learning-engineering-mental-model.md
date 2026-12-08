---
layout: post
title: "AI and Machine Learning: An Engineering Mental Model"
description: "Connecting deterministic software, machine learning, data, architectures, training and inference in one engineering map."
date:   2026-12-08 18:00:00 +1000
categories: DevOps
---

While working through Stéphane Maarek's AWS Certified AI Practitioner course, I realised that my difficulty was not necessarily the mathematics. It was knowing where each term belonged. A transformer, an SVM, a tensor and a training dataset were all appearing in the same discussion, but they do not describe the same kind of thing.

These are my personal learning notes from **8 December 2026**. I wanted one picture that connects the entire journey, from a business requirement to a model running inside an application. This is a conceptual reference, not a record of a production ML deployment.

## 1. Start with the business problem, not the model

In mainstream software engineering, we often implement explicit rules. Given a known contribution rate and an eligible salary, a superannuation system can calculate the contribution using a deterministic formula. The same inputs and state should produce the same result.

Machine learning is useful when we cannot easily express the relevant patterns as rules. Predicting whether a member is likely to leave a fund is a different kind of problem: historical data may help us estimate a future outcome.

| Business problem | Suitable starting point |
| --- | --- |
| Calculate a contribution under a known rule | Deterministic business logic |
| Predict whether a claim is fraudulent | ML classification |
| Estimate a claim settlement amount | ML regression |
| Discover member behaviour groups | ML clustering |
| Draft a customer letter | Generative AI, with controls |

This is not a distinction between exact computers and random computers. A trained ML model can itself perform deterministic inference, and conventional software can use probabilistic algorithms. The distinction is whether the relevant behaviour is explicitly specified or learned from data. Neither approach guarantees correctness.

## 2. The complete mental model

![Master AI engineering map connecting business problem, data, learning paradigms, models, optimisation, evaluation, inference and application engineering]({{ '/assets/images/ai-ml-mental-model/01-master-map.svg' | relative_url }})

I use the map as a set of questions rather than a rigid waterfall. The problem determines which data and learning approach are relevant. The model choice determines the implementation and training machinery. Evaluation determines whether the result is useful enough to deploy. Monitoring feeds evidence back into the system.

There are several independent dimensions. Classification and regression describe the problem. Supervised and unsupervised describe how learning is organised. CNN and Transformer describe network architecture. SVM and XGBoost describe other modelling approaches. PyTorch is an implementation framework, not a competing model. Gradient descent is an optimisation method, not a model family.

The practical benefit of separating these concepts is that I can ask a precise question when a new term appears: *which responsibility does it have?*

## 3. Engineering does not disappear when we introduce ML

Imagine an insurance claims platform. An ML component might estimate fraud risk; a deterministic workflow can route high-risk claims to an assessor. Access control, audit records, idempotency, data validation and payment rules remain application engineering responsibilities.

A good prediction is not necessarily a good business decision. Even a high accuracy score can conceal unacceptable false negatives in an imbalanced fraud dataset. The threshold and operational controls should reflect the consequences of incorrect predictions, privacy obligations and the need for human review.

## 4. How the pieces connect to my learning project

In my Python RAG learning exercise, I used an existing embedding model to represent documents and queries numerically, then implemented similarity-based retrieval and Top-K selection. The learned embedding model and the explicit retrieval logic complement each other. This is a useful small-scale example of a hybrid system.

The next two notes expand the master picture:

- [Part 2 — Inside the model: architectures, algorithms and frameworks]({% post_url 2026-12-08-understanding-ml-models-and-architectures %})
- [Part 3 — From data to a trained model: learning, validation and inference]({% post_url 2026-12-08-machine-learning-training-to-inference %})

## Takeaway

My objective as an engineer is not to replace every business rule with AI. It is to understand the nature of the problem, identify where learning provides value, and retain the engineering controls needed to deliver a reliable outcome.

## References

- Stéphane Maarek, *AWS Certified AI Practitioner Slides v20*, pp. 132–156 and 193 (personal course notes). Lifecycle concepts on pp. 172–192 are a preview, not a claim that my revision is complete.
- [Existing Python RAG learning repository](https://github.com/joshis1/AWS/tree/master/resources/labs/generative-ai/rag-learning)

*The diagrams and insurance/superannuation scenarios are my supplementary learning examples; no real customer records or production system are represented.*
