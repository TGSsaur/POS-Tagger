# 🏷️ Part-of-Speech (POS) Tagger Using Bigram and Trigram Models

### Natural Language Processing | Statistical Language Modeling | Sequence Tagging

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![NLP](https://img.shields.io/badge/NLP-Part--of--Speech%20Tagging-green)
![Models](https://img.shields.io/badge/Models-Bigram%20%7C%20Trigram-purple)
![Dataset](https://img.shields.io/badge/Dataset-Penn%20Treebank-orange)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow)
![Accuracy](https://img.shields.io/badge/Best%20Accuracy-90.38%25-brightgreen)

---

## 📖 Project Overview

**Part-of-Speech (POS) Tagger** is a Natural Language Processing (NLP) project focused on identifying and assigning grammatical categories to words in a sentence using statistical language modeling techniques.

The project explores **Bigram and Trigram POS Tagging Models** using the **Penn Treebank (PTB) tagset**.

The primary objective is to investigate how the number of POS tag categories affects tagging accuracy.

Two different tagging configurations are evaluated:

1. **Fine-Grained POS Tagging:** Classification using 36 POS tags.
2. **Coarse-Grained POS Tagging:** Classification using four generalized POS categories.

The experiments demonstrate that reducing the number of POS categories from 36 to 4 improves the reported tagging accuracy from **82.87% to 90.38%**.

---

## 🎯 Project Objectives

The primary objectives of this project are:

- Implement statistical POS tagging using Bigram and Trigram models.
- Understand grammatical relationships between consecutive words.
- Explore the Penn Treebank POS tagset.
- Evaluate POS tagging performance using 36 grammatical categories.
- Analyze class-wise prediction accuracy.
- Group fine-grained POS tags into four generalized categories.
- Compare tagging accuracy before and after tag grouping.
- Investigate the impact of unknown and ambiguous tags.
- Understand the relationship between tagset complexity and model performance.

---

## 🧠 What is Part-of-Speech Tagging?

Part-of-Speech tagging is the process of assigning grammatical labels to words based on their meaning and context within a sentence.

Common grammatical categories include:

- Nouns
- Verbs
- Adjectives
- Adverbs
- Pronouns
- Determiners
- Prepositions
- Conjunctions

### Example

**Input Sentence:**

```text
The quick brown fox jumps over the lazy dog.
```

**Example POS Tags:**

```text
The    → DT
quick  → JJ
brown  → JJ
fox    → NN
jumps  → VBZ
over   → IN
the    → DT
lazy   → JJ
dog    → NN
```

POS tagging plays an important role in:

- Natural Language Understanding
- Named Entity Recognition
- Information Extraction
- Text Classification
- Machine Translation
- Question Answering
- Syntactic Parsing

---

## 📚 Dataset: Penn Treebank (PTB)

The project uses the **Penn Treebank POS tagset** for grammatical classification.

Penn Treebank provides standardized grammatical labels used in NLP research.

### Examples of POS Tags

| POS Tag | Description | Example |
|---------|-------------|---------|
| NN | Singular or mass noun | Book |
| NNS | Plural noun | Books |
| NNP | Proper noun, singular | John |
| NNPS | Proper noun, plural | Americans |
| VB | Verb, base form | Run |
| VBD | Verb, past tense | Walked |
| VBG | Verb, gerund | Running |
| VBN | Verb, past participle | Written |
| VBP | Verb, non-third-person singular present | Walk |
| VBZ | Verb, third-person singular present | Walks |
| JJ | Adjective | Beautiful |
| JJR | Comparative adjective | Better |
| JJS | Superlative adjective | Best |
| RB | Adverb | Quickly |
| RBR | Comparative adverb | Faster |
| RBS | Superlative adverb | Fastest |
| DT | Determiner | The |
| IN | Preposition or subordinating conjunction | In |
| PRP | Personal pronoun | He |
| PRP$ | Possessive pronoun | His |
| CC | Coordinating conjunction | And |
| CD | Cardinal number | Five |
| MD | Modal | Can |
| TO | Infinitival marker | To |

### POS Tag Reference

[Penn Treebank POS Tag Reference](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html)

---

## 🔬 Methodology

The project investigates statistical POS tagging using Bigram and Trigram language models.

### 1. Bigram POS Tagging

A Bigram model predicts the current POS tag based on the preceding tag.

The transition probability is represented as:

\[
P(t_i \mid t_{i-1})
\]

Where:

- `t_i` represents the current POS tag.
- `t_{i-1}` represents the previous POS tag.

The model uses relationships between consecutive tags to estimate the most likely grammatical sequence.

### 2. Trigram POS Tagging

A Trigram model considers the previous two POS tags when predicting the current tag.

The transition probability is represented as:

\[
P(t_i \mid t_{i-2}, t_{i-1})
\]

Where:

- `t_i` represents the current POS tag.
- `t_{i-1}` represents the previous POS tag.
- `t_{i-2}` represents the tag before the previous tag.

By considering additional context, the Trigram model can capture more complex grammatical dependencies.

---

## 📊 Experimental Results

Two experiments were conducted using different POS tag configurations.

### Experiment 1: POS Tagging with 36 Tags

The first experiment evaluated tagging performance using 36 POS categories.

**Overall Accuracy: 82.87%**

The reported accuracy was:

```text
82.87272504442674%
```

The results indicated that unknown tags and grammatical ambiguity affected tagging performance.

### Selected Class-Wise Accuracy

| POS Tag | Accuracy (%) |
|---------|-------------:|
| WRB | 89.74 |
| DT | 98.98 |
| NNP | 73.34 |
| PRP | 91.99 |
| NN | 87.66 |
| VBD | 79.12 |
| CC | 96.16 |
| TO | 99.78 |
| VBN | 66.74 |
| PRP$ | 96.00 |
| VB | 85.29 |
| NNS | 76.64 |
| IN | 99.08 |
| MD | 93.55 |
| VBG | 42.11 |
| VBP | 66.81 |
| WP | 92.73 |
| CD | 76.11 |
| JJR | 70.83 |
| VBZ | 83.42 |
| JJS | 70.45 |

**Observation:**

Certain POS categories achieved high accuracy, while others were
