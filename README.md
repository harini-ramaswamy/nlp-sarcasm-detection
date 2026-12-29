# nlp-sarcasm-detection

# Sarcasm Detection in Human and AI-Generated Text

A Natural Language Processing (NLP) research project investigating the effectiveness of transformer-based models and advanced LLM prompting strategies in detecting sarcasm across human-written, AI-generated, and AI-edited text.

## Overview

Sarcasm presents a unique challenge in natural language understanding because the intended meaning of a statement often differs from its literal interpretation. This project explores how modern language models interpret linguistic ambiguity, contextual cues, exaggeration, and implicit sentiment across different sources of text.

The objective is to evaluate whether advanced prompting and reasoning techniques improve classification performance and generalization beyond traditional NLP approaches.

## Methodology

- Evaluated traditional TF-IDF-based classification approaches and pretrained transformer representations.
- Investigated transformer-based models for contextual language understanding.
- Compared multiple LLM prompting and reasoning strategies:
  - Zero-shot prompting
  - Few-shot prompting
  - Chain-of-Thought (CoT)
  - Chain-of-Critique (CoC)
  - Bag-of-Critiques (BoC)
  - Group-of-Critiques (GoC)
- Evaluated model performance using macro F1 scores.
- Conducted manual error analysis across 80 misclassified examples to identify recurring linguistic and contextual failure patterns.

## Results

| Model | Best Prompting Strategy | Macro F1 |
|---|---|---:|
| Claude Haiku 5.5 | Chain-of-Thought | 0.771 |
| GPT-6 Luna | Few-shot | 0.780 |
| GPT-6.2 Astra | Bag-of-Critiques | **0.787** |

The best-performing model achieved a macro F1 score of **78.7%** using Bag-of-Critiques prompting.

## Key Findings

- Advanced reasoning strategies can improve sarcasm classification, although their effectiveness varies across model architectures.
- More complex prompting strategies do not consistently outperform simpler approaches.
- Exaggeration, implicit criticism, contextual ambiguity, and emotional emphasis remain significant sources of misclassification.
- Manual error analysis provides valuable insight into model behavior beyond aggregate performance metrics.

## Technologies and Concepts

- Python
- Natural Language Processing
- Transformer Architectures
- Large Language Models
- Prompt Engineering
- Text Classification
- Model Evaluation
- Error Analysis

## Future Work

- Investigate hybrid approaches combining fine-tuned classifiers with LLM-based reasoning.
- Incorporate additional conversational context.
- Improve generalization across human-generated and synthetic text.
- Explore applications in sentiment analysis, content moderation, and contextual language understanding.

## Academic Context

Developed as part of graduate-level Natural Language Processing research at Virginia Tech.
