---
layout: post
title: "Inside Machine Learning: Architectures, Algorithms and Frameworks"
description: "A practical taxonomy of traditional ML and deep learning, with MiniLM, tensors and the Python RAG stack."
date:   2026-12-08 18:01:00 +1000
categories: DevOps
---

During my AI Practitioner revision, I kept asking whether CNN, SVM, GPT and PyTorch were all models. My software engineering background gave me a useful starting point: an architecture defines structure, an algorithm defines computational steps, and an implementation framework provides tools to realise them.

This note expands [Part 1 — the engineering mental model]({% post_url 2026-12-08-ai-machine-learning-engineering-mental-model %}). It is a personal learning reference from **8 December 2026**, not a claim that I implemented these architectures from scratch.

## 1. Where model families belong

![Traditional machine learning and deep learning taxonomy with cross-cutting optimisation and implementation]({{ '/assets/images/ai-ml-mental-model/02-model-taxonomy.svg' | relative_url }})

Deep learning is a subset of machine learning. The diagram is a simplified study taxonomy: GANs and diffusion models are generative approaches that can incorporate other architectures, and residual connections are not exclusive to ResNet.

| Traditional ML approach | Mental anchor |
| --- | --- |
| SVM — Support Vector Machine | Find a separating boundary with a large margin; also supports regression |
| XGBoost — Extreme Gradient Boosting | Combine sequential tree contributions to improve predictions |
| Linear regression | Estimate a numerical target with a linear relationship |
| K-means | Discover groups by assigning points to nearby cluster centres |

SVM is not a clustering algorithm just because it works with distances. Both SVM and XGBoost can solve supervised classification problems. Neither is normally the optimiser used to train a CNN.

## 2. Deep learning terminology

| Term | What I associate with it |
| --- | --- |
| CNN — Convolutional Neural Network | Learned filters; image recognition. My DSP analogy is a filter whose coefficients are learned during training, then ordinarily fixed at inference. |
| RNN — Recurrent Neural Network | Previous state influences subsequent processing; useful for sequences. Historical data alone does not imply an RNN is needed. |
| ResNet — Residual Network | Shortcut connections help train deep networks. They do not generally eliminate the intermediate computations. |
| Transformer | Attention-based architecture that builds contextual representations. |
| GPT / BERT / MiniLM | Transformer-based families. GPT is typically associated with generation, BERT with understanding, MiniLM with compact representations. |
| WaveNet | Audio waveform generation. |
| GAN — Generative Adversarial Network | Generator and discriminator compete. Adversarial means competing, not realistic. |
| Diffusion | Learns to reverse a noise-adding process; can generate new content from noise. |

GPT is not a generic name for all transformer models. Different model families can share architectural principles without sharing an identical implementation. Multimodal models can accept multiple forms of input, such as text, images and audio, without necessarily producing multiple output modalities.

## 3. Training is not the same as model design

A neural architecture specifies how information flows. Weights are learned numerical parameters. A loss function measures how far the predictions are from the training objective. Backpropagation calculates gradients, and an optimiser such as gradient descent or Adam uses them to update parameters.

My engineering memory hook is a gradient as a slope. If increasing a weight increases loss, gradient descent generally adjusts the weight in the opposite direction. In simplified chains, repeated multiplication by 0.5 makes a gradient very small; repeated multiplication by 2 can make it large. This illustrates vanishing and exploding gradients, not an exact calculation for a real model. Residual connections provide additional paths for information and gradients, commonly expressed as `y = F(x) + x`.

Gradient descent is not itself a model and can optimise traditional models as well as neural networks. Bias and variance describe aspects of prediction error and sensitivity to training data, not optimisation algorithms.

## 4. PyTorch, tensors and my MiniLM example

![MiniLM embedding inference, mean pooling, cosine similarity and top-K retrieval responsibilities]({{ '/assets/images/ai-ml-mental-model/03-rag-stack.svg' | relative_url }})

PyTorch is a framework for tensor computation, automatic differentiation and neural network execution. Python is the programming language. A tensor is a numerical array: a scalar is rank zero, a vector rank one and a matrix rank two. An embedding containing 384 values is a rank-one tensor, even though we describe it as a 384-dimensional vector.

In my RAG exercise I used `all-MiniLM-L6-v2` through Sentence Transformers. Its six transformer layers create contextual token representations; mean pooling combines those representations (excluding padding) into a sentence embedding. The usual PyTorch backend executes the model operations. The exact local backend and token count have not been rechecked for this note.

{% highlight python %}
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("all-MiniLM-L6-v2")
query = model.encode("How do I submit an insurance claim?")
# Illustrative inspection, not a new executed lab:
print(query.shape)  # expected (384,) for one unbatched query
{% endhighlight %}

For an illustrative collection of 10,000 chunks, the document embedding matrix has shape `(10000, 384)`: 10,000 vectors, not 3,840,000 vectors. It contains 3,840,000 numerical values. Cosine similarity compares the query vector against document vectors; the min-heap keeps the most relevant K candidates. Contextual understanding occurs inside the embedding model, not inside cosine similarity.

## Takeaway

The mental distinction I want to retain is model family versus architecture versus optimisation versus implementation framework versus trained model. A trained model contains learned parameters and a defined computational structure; inference uses that model on new inputs. The application determines how to use the result.

Continue to [Part 3 — the learning and evaluation lifecycle]({% post_url 2026-12-08-machine-learning-training-to-inference %}).

## References

- Stéphane Maarek, *AWS Certified AI Practitioner Slides v20*, pp. 137–145 (course terminology); gradients, tensor shapes and RAG connections are supplementary explanations.
- [MiniLM embedding model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [PyTorch tensor documentation](https://pytorch.org/docs/stable/tensors.html)
- [Existing Python RAG learning repository](https://github.com/joshis1/AWS/tree/master/resources/labs/generative-ai/rag-learning)

*The code and diagrams explain the learning exercise. No new execution, model training or production deployment is claimed.*
