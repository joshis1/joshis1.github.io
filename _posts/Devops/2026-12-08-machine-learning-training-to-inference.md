---
layout: post
title: "From Data to a Trained Model: The Machine Learning Lifecycle"
description: "A software engineering view of labels, learning paradigms, feature engineering, model selection and independent testing."
date:   2026-12-08 18:02:00 +1000
categories: DevOps
---

My next question after understanding model families was how we actually decide which model to use. In software engineering I usually know the business rules and write code against those rules. In ML, the data, learning objective and evaluation criteria shape the behaviour of the trained model.

This is the third part of my **8 December 2026** learning notebook. It builds on [the master mental model]({% post_url 2026-12-08-ai-machine-learning-engineering-mental-model %}) and [the model and framework taxonomy]({% post_url 2026-12-08-understanding-ml-models-and-architectures %}). I have revised the course material through page 156; later learning methods and metrics are included here as a reference for upcoming revision, not as completed mastery.

## 1. Separate problem, data and learning method

A label is a known target outcome, not necessarily a category. A claim settlement amount is a numerical label. A fraud flag is a categorical label. Structured means a predefined schema, not that the data has been grouped into categories. A photograph may be unstructured and labelled at the same time.

| Learning paradigm | How the learning signal is supplied |
| --- | --- |
| Supervised | Known target outcomes; classification or regression |
| Unsupervised | Discover patterns without predefined target labels, e.g. clustering |
| Semi-supervised | Use a small labelled dataset with additional unlabelled data |
| Self-supervised | Derive training targets from the data itself, e.g. missing or next tokens |
| Reinforcement learning | Learn actions from rewards in an environment |

Reinforcement learning from human feedback (RLHF) uses human preferences to inform a reward-based alignment process. This is a preview of the later course slides. These paradigms are independent of the traditional-versus-deep distinction: for example, both SVM and CNN can be used for supervised classification.

## 2. Data quality and feature engineering

Garbage in, garbage out is a familiar engineering principle. Incorrect fraud labels can lead a sophisticated model to learn incorrect patterns. Increasing model complexity does not fix unreliable labels.

A feature is an input variable. The terminology became easier once I connected it to familiar data operations:

- Extraction: derive useful information, such as debt-to-income ratio.
- Selection: retain useful variables, such as income and balance, and remove irrelevant ones.
- Transformation: convert representation, such as scaling monetary values.

These operations can overlap in practice. For a fair evaluation, fit learned preprocessing only on training data and apply it consistently to validation and test data.

## 3. Train candidate models, validate, then test

![Training, validation and test splits with candidate SVM and XGBoost models and independent final evaluation]({{ '/assets/images/ai-ml-mental-model/04-training-lifecycle.svg' | relative_url }})

Imagine a labelled dataset of 10,000 historical claims. The 70/15/15 split in the diagram is illustrative. I would fit suitable candidates on the same training split, use the validation split to compare configurations and reserve the test split for final independent evaluation. Depending on the problem, time-based or group-based splits may be necessary to avoid leakage. The test data must not become another tuning dataset.

This is not a prescription to send the same data into every possible architecture. Model suitability, input representation and business constraints matter. Cross-validation can also be useful for model selection. The diagram illustrates a conventional supervised workflow, not a universal training process.

## 4. What makes the result good enough?

The following are revision anchors for the upcoming pages, rather than a report of completed experiments.

Underfitting means the model fails to learn sufficiently useful patterns even in training data. Overfitting means the model fits training data well but generalises poorly. Bias and variance help reason about these problems. Hyperparameters such as learning rate, batch size and number of epochs influence the learning process; learned weights are model parameters, not hyperparameters.

For classification, consider a fictional fraud evaluation: 80 frauds detected correctly, 20 frauds missed, 40 genuine claims flagged and 860 genuine claims correctly cleared. These are illustrative counts, not measured results.

- Precision = 80 / (80 + 40) = 66.7%: of flagged claims, how many were fraud?
- Recall = 80 / (80 + 20) = 80%: of actual frauds, how many were detected?
- Accuracy = (80 + 860) / 1,000 = 94%: overall correct decisions.
- F1 = 2 × precision × recall / (precision + recall) = approximately 72.7%: balance between precision and recall.

AUC-ROC summarises how well a classifier distinguishes classes across thresholds. For regression, MAE averages absolute errors, RMSE gives larger errors more influence, MAPE expresses relative error (problematic near zero actual values), and R² measures fit relative to a mean-prediction baseline. The appropriate metric depends on business consequences, not simply the largest number.

## 5. Inference and application responsibilities

After selecting and evaluating a model, we can deploy it for inference: new data goes in and predictions come out. Real-time inference serves immediate decisions; batch inference processes groups of records. Edge inference can reduce network dependency and latency where a suitable model fits the device constraints.

Monitoring is not an optional afterthought. Track prediction quality, data drift, latency, operational cost and business outcomes. Retrain when evidence justifies it. Maintain security, access control and human review where needed. This is where my enterprise delivery background connects to ML operations.

## Takeaway

The order of questions matters: what outcome do we want, what learning signal is available, which model is suitable, how will we train and evaluate it, and how will we operate it safely? I expect this mental model to make the later SageMaker lessons more meaningful.

## References

- Stéphane Maarek, *AWS Certified AI Practitioner Slides v20*, pp. 146–156 (revised), pp. 157–193 (reference for subsequent revision).
- [Part 1 — AI and machine learning: an engineering mental model]({% post_url 2026-12-08-ai-machine-learning-engineering-mental-model %})
- [Part 2 — Inside machine learning: architectures, algorithms and frameworks]({% post_url 2026-12-08-understanding-ml-models-and-architectures %})

*All datasets, metrics and business scenarios in this article are illustrative. No model comparison or production deployment was performed for this note.*
