# Phase 4: Theory Questions — Medium Priority + Exam Strategy (~8P)

This phase covers theory topics that appeared on **only one past exam** — they might return, they might not. We also cover topics from the most recent exam (Exam D) that have **official model answers**, making them easy to prepare. Finally, this phase includes exam strategy and a mock exam walkthrough.

**Priority logic:**
- Exam D one-timers (have official answers) → prepare these — they represent the professor's current thinking
- Exam C one-timers (no official answers) → know the definitions from lectures
- Exam B one-timers → brief coverage
- Exam A one-timers → lowest priority (oldest format, many topics dropped)

---

## GROUP A: EXAM D TOPICS — Official Answers Available

These appeared on the most recent exam (March 2025) for the first time. The professor provided official model answers. They represent the current direction of the exam and are worth preparing.

---

### TOPIC 1: GPT-3 TRAINING DATA + OBJECTIVE (Exam D — 2P)

> **ASKED ON EXAM** — Exam D March 2025 (2P). First time tested explicitly. GPT-3 is the foundation of modern LLMs — this is core knowledge.

#### What Is This About?

GPT-3 is the large language model that kicked off the "LLM revolution." The exam asks two things: (1) what data was it trained on, and (2) what was the training objective (what was the model learning to do)?

GPT-3 belongs to the GPT family (Generative Pre-trained Transformer). The key idea: train a massive decoder-only transformer on enormous amounts of text, using a simple objective — predict the next token.

#### The Exam Question (Verbatim)

**Exam D, Task 8f (2P):**

> What training data and which training objective were used to train GPT-3? (2P)

#### Exam-Ready Answer

> **Training data:** GPT-3 was trained on a large-scale web text corpus including **Common Crawl** (filtered), **WebText2**, **Books1 & Books2**, and **Wikipedia** — totaling over 600GB of text.
>
> **Training objective:** **Autoregressive language modeling (next-token prediction)** — the model learns to predict the next token given all previous tokens in the sequence.

#### How to Earn Both Points

- **1P** for the training data (mention web text / Common Crawl / books — don't need to list all)
- **1P** for the objective (say "next-token prediction" or "autoregressive language modeling")

#### Key GPT Family Facts

| Model | Year | Parameters | Data | Key Innovation |
|-------|------|-----------|------|---------------|
| GPT-1 | 2018 | 117M | BookCorpus | Transformer-based LM + fine-tuning |
| GPT-2 | 2019 | 1.5B | WebText (40GB) | Zero-shot task transfer |
| GPT-3 | 2020 | 175B | 600GB+ web text | Emergent few-shot learning |

---

### TOPIC 2: WHEN RL IS USED IN LLM TRAINING (Exam D — 1P)

> **ASKED ON EXAM** — Exam D March 2025 (1P). A 1-point question with a direct answer. Easy point if you know the RLHF pipeline.

#### What Is This About?

Modern LLMs go through multiple training stages. Reinforcement learning (RL) is used at a specific stage — **after** the model has already been pre-trained and fine-tuned, as part of aligning the model with human preferences.

The pipeline looks like this:

```
Stage 1: Pre-training (next-token prediction on massive text)
    ↓
Stage 2: Supervised Fine-Tuning / Instruction Tuning (on instruction-response pairs)
    ↓
Stage 3: RLHF ← RL is used HERE
    ↓
Deployed model (e.g., ChatGPT)
```

#### The Exam Question (Verbatim)

**Exam D, Task 8h (1P):**

> At what stage of LLM training is reinforcement learning (RL) used? (1P)

#### Exam-Ready Answer

> RL is used during the **RLHF (Reinforcement Learning from Human Feedback)** stage, which occurs **after supervised fine-tuning** (instruction tuning). In this stage, a reward model trained on human preference data is used to further optimize the LLM's outputs to align with human preferences.

#### What RLHF Actually Does (In Case They Ask More)

1. **Train a reward model:** Humans compare pairs of model outputs and indicate which is better. A reward model learns to predict these preferences.
2. **Optimize with RL:** The LLM is further trained to maximize the reward model's score, while a KL-divergence penalty prevents the model from drifting too far from the fine-tuned version.

---

### TOPIC 3: TRANSFER LEARNING (Exam D — 1P)

> **ASKED ON EXAM** — Exam D March 2025 (1P). A definition question. The concept underpins all modern NLP.

#### What Is This About?

Transfer learning is the idea that you don't train a model from scratch for every task. Instead, you **pre-train** on a large general corpus (learning language structure, facts, reasoning), then **adapt** to your specific task with much less data.

This is why BERT and GPT work so well — they transfer knowledge from pre-training to downstream tasks.

#### The Exam Question (Verbatim)

**Exam D, Task 8j (1P):**

> What is "transfer learning"? (1P)

#### Exam-Ready Answer

> Transfer learning is the technique of taking a model **pre-trained on one task** (typically language modeling on a large corpus) and **adapting it to a different but related downstream task**, leveraging the knowledge learned during pre-training. For example, GPT is pre-trained on next-token prediction, then fine-tuned for question answering.

---

### TOPIC 4: PARAMETER VS HYPERPARAMETER (Exam D — 2P)

> **ASKED ON EXAM** — Exam D March 2025 (2P). Requires knowing the distinction AND giving examples for an LLM.

#### What Is This About?

This is a fundamental ML distinction:

- **Parameter:** A value the model **learns during training**. You don't set these — the training process discovers them. They are the "knowledge" stored in the model.
- **Hyperparameter:** A value **you set before training starts**. These control the training process and model architecture, but are not learned from data.

#### The Exam Question (Verbatim)

**Exam D, Task 8d (2P):**

> What's the difference between a parameter and a hyperparameter? Give an example of each for an LLM. (2P)

#### Exam-Ready Answer

> A **parameter** is a learnable weight in the model that is **optimized during training** — for example, the attention weights or embedding matrix in an LLM.
>
> A **hyperparameter** is a configuration setting **chosen before training** that is not learned — for example, the learning rate, number of transformer layers, or batch size.

#### How to Earn Both Points

- **1P** for the distinction (learned vs pre-set)
- **1P** for correct examples of each for an LLM

#### Common Examples

| Parameters (Learned) | Hyperparameters (Set by You) |
|----------------------|---------------------------|
| Attention weights ($W_Q, W_K, W_V$) | Learning rate |
| Embedding matrix | Number of layers |
| Feed-forward network weights | Hidden dimension ($d_{\text{model}}$) |
| Layer normalization parameters | Batch size |
| Output projection weights | Number of attention heads |

---

### TOPIC 5: IMBALANCED DATA SOLUTIONS (Exam D — 2P)

> **ASKED ON EXAM** — Exam D March 2025 (2P). A practical ML question — name 2 techniques for handling class imbalance.

#### What Is This About?

In NLP classification tasks (e.g., spam detection, hate speech), you often have **imbalanced data** — far more examples of one class than the other. For example, 95% of emails are not spam, only 5% are spam. A naive model could just predict "not spam" every time and get 95% accuracy — useless.

The exam asks for techniques to handle this.

#### The Exam Question (Verbatim)

**Exam D, Task 8c (2P):**

> Name 2 ways to deal with highly imbalanced data in NLP classification tasks. (2P)

#### Exam-Ready Answer

> 1. **Oversampling the minority class or undersampling the majority class** — duplicate examples from the rare class (or remove examples from the common class) to balance the training data.
>
> 2. **Using class-weighted loss functions** — assign higher weights to minority class examples during training, so misclassifying a rare example incurs a larger penalty than misclassifying a common one.

#### Other Acceptable Answers (Any 2 Will Work)

- Data augmentation (generate synthetic examples for the minority class)
- SMOTE (Synthetic Minority Over-sampling Technique)
- Using appropriate evaluation metrics (F1 instead of accuracy)
- Stratified sampling during train/test splits

---

### TOPIC 6: EMBEDDING LAYER FUNCTION (Exam D — 1P)

> **ASKED ON EXAM** — Exam D March 2025 (1P). A 1-sentence definition question.

#### What Is This About?

The embedding layer is the very first component of any neural language model. It takes a **token ID** (an integer, like 4728 for the word "cat") and converts it into a **dense vector** (like [0.23, -0.41, 0.87, ...]) that the neural network can actually work with.

Think of it as a lookup table: token ID in → vector out.

#### The Exam Question (Verbatim)

**Exam D, Task 8i (1P):**

> What does the embedding layer of an LLM do? (1P)

#### Exam-Ready Answer

> The embedding layer converts **discrete token IDs** into **continuous dense vector representations** (embeddings) that can be processed by the neural network layers. It acts as a lookup table mapping each token index to a learned vector of dimension $d_{\text{model}}$.

---

### TOPIC 7: TOKENIZER COMPARISON METRIC (Exam D — 1P)

> **ASKED ON EXAM** — Exam D March 2025 (1P). **Special note from official solutions:** "This question was based on a guest lecture and is not expected to be known by students." You may still encounter it — the answer is simple.

#### The Exam Question (Verbatim)

**Exam D, Task 8m (1P):**

> Which metric can we use to compare the performance of different tokenizers, for example, monolingual vs multilingual tokenizers? (1P)

#### Exam-Ready Answer

> **Fertility** — the average number of tokens per word. A lower fertility indicates a more efficient tokenizer (it produces shorter token sequences). This is especially useful for comparing monolingual vs multilingual tokenizers, since multilingual tokenizers often over-segment low-resource languages.

#### Why This Matters

A multilingual tokenizer might turn the English word "running" into 1 token but the Swahili equivalent into 5 tokens. Higher fertility (more tokens per word) means longer sequences, higher computation cost, and degraded performance for that language.

---

## GROUP B: EXAM C TOPICS — From Student Protocol

These appeared on Exam C (a student reconstruction — no official model answers available). The answers below are synthesized from lecture content.

---

### TOPIC 8: LLM AGENTS (Exam C — ~2P)

> **ASKED ON EXAM** — Exam C only. A relatively new topic reflecting the trend toward AI agents.

#### What Is This About?

An LLM agent is more than just a chatbot. While a regular LLM only **reacts** to inputs (you ask, it answers), an agent can **proactively** plan, use tools, and take actions in the real world.

The key components:
- **Brain:** The LLM (reasoning engine)
- **Body:** Tools — functions the LLM can call (web search, code execution, database queries, etc.)
- **Workflow:** A Thought-Action-Observation cycle (the agent thinks about what to do, takes an action, observes the result, then thinks again)

#### The Exam Question (Verbatim)

**Exam C, Task 8a:**

> What are LLM agents?

#### Exam-Ready Answer

> An LLM agent is a system that uses an LLM as its **core reasoning engine** to understand natural language, **reason and plan**, and **interact with its environment** through tools. Unlike plain LLMs which are reactive (only respond to inputs with static knowledge), agents are **proactive** — they can set goals, plan actions, execute them, and observe results. An agent has two main parts: a "brain" (the LLM) and a "body" (tools — functions like web search, code execution, or API calls). The agent operates in a **Thought-Action-Observation cycle**.

#### Examples

- Personal virtual assistants (planning a trip: search flights, book hotel, make calendar entries)
- Customer service chatbots (look up order, issue refund, send confirmation)
- ReAct prompting = Chain-of-Thought + action execution in a loop

---

### TOPIC 9: IN-CONTEXT LEARNING (Exam C — ~2P)

> **ASKED ON EXAM** — Exam C only. Closely related to few-shot prompting (Phase 3 Topic 12 covers chain-of-thought).

#### What Is This About?

In-context learning is the ability of a large language model to learn a new task **at inference time** — not by updating its weights, but simply by seeing examples in the prompt. You put a few input-output examples in the prompt, and the model "learns" the pattern from those examples.

This was GPT-3's breakthrough discovery: at sufficient scale, models can learn tasks from just a few examples in the prompt, without any gradient updates.

#### The Exam Question (Verbatim)

**Exam C, Task 8c:**

> What is "In-context" learning, which prompting method it comes under?

#### Exam-Ready Answer

> In-context learning is the ability of a language model to **learn a new task from examples provided in the prompt**, without any gradient updates to the model parameters. It comes under **few-shot prompting** — you prepend a small number of input-output demonstration examples before the actual query. The model infers the task pattern from these examples in a single forward pass. This was identified as an emergent property of large-scale models like GPT-3.

#### Key Distinction

- In-context learning = **no weight updates** (just a forward pass with examples in the prompt)
- Fine-tuning = **weight updates** (actual gradient steps on training data)

Despite the word "learning," in-context learning is not true learning in the traditional sense — the model's parameters don't change.

---

### TOPIC 10: BERT — HOW IT DIFFERS (Exam C — ~2P)

> **ASKED ON EXAM** — Exam C only. This tests understanding of BERT's unique properties compared to GPT-style models.

#### What Is This About?

BERT (Bidirectional Encoder Representations from Transformers) is fundamentally different from GPT and other autoregressive LLMs. The key differences:

1. **Bidirectional vs unidirectional:** BERT looks at both left AND right context simultaneously. GPT only looks left-to-right (autoregressive).
2. **Masked Language Modeling (MLM) vs next-token prediction:** BERT randomly masks 15% of tokens and predicts what was masked. GPT predicts the next token given all previous tokens.
3. **Encoder-only vs decoder-only:** BERT is an encoder (designed for understanding). GPT is a decoder (designed for generation).

#### The Exam Question (Verbatim)

**Exam C, Task 8f:**

> How BERT is different from other LLM models? Mention one drawback as well.

#### Exam-Ready Answer

> BERT differs from other LLMs in that it is a **bidirectional** encoder-only transformer that uses **Masked Language Modeling (MLM)** instead of autoregressive next-token prediction. While models like GPT process text left-to-right, BERT attends to both left and right context jointly, giving it richer representations for understanding tasks. BERT also uses a **Next Sentence Prediction (NSP)** objective during pre-training.
>
> **Drawback:** BERT **cannot generate text** — it is not an autoregressive language model. It is designed for "analysis" tasks (classification, NER, question answering) rather than text generation.

#### BERT Key Facts

| Property | BERT | GPT |
|----------|------|-----|
| Direction | Bidirectional | Left-to-right only |
| Architecture | Encoder-only | Decoder-only |
| Pre-training objective | Masked LM + NSP | Next-token prediction |
| Good at | Classification, NER, QA | Text generation |
| Can generate text? | No (not autoregressive) | Yes |
| BERT-Base | 12 layers, 110M params | — |
| BERT-Large | 24 layers, 340M params | — |

---

### TOPIC 11: MULTILINGUAL LANGUAGE MODELS (Exam C — ~2P)

> **ASKED ON EXAM** — Exam C only. Also tangentially related to Exam D's tokenizer metric question (Topic 7 above).

#### What Is This About?

Multilingual LMs are models trained on text from many languages simultaneously (e.g., mBERT trained on 104 languages, XLM-R). The key benefit is **cross-lingual transfer** — fine-tune on English data, and the model can also perform the task in German, French, etc.

#### The Exam Question (Verbatim)

**Exam C, Task 8b:**

> Training method for Multilingual Language Model and mention one problem and solution to it?

#### Exam-Ready Answer

> **Training method:** Multilingual LMs are trained on large-scale text data from **many languages simultaneously**, typically using the same pre-training objectives as monolingual models (e.g., masked language modeling for mBERT, autoregressive LM for multilingual GPT). This enables **cross-lingual transfer** — knowledge from one language transfers to others.
>
> **Problem:** **Data imbalance** — languages hugely differ in data availability. High-resource languages (English, German) have billions of tokens, while low-resource languages have very little data, leading to poor performance for those languages.
>
> **Solution:** **Up-sampling low-resource languages** during training to balance the data distribution, so the model doesn't overwhelmingly favor high-resource languages.

#### Other Acceptable Problem-Solution Pairs

| Problem | Solution |
|---------|----------|
| Oversegmentation of low-resource languages (tokenizer splits words into too many pieces) | Use language-specific tokenizers or increase vocabulary size |
| Curse of multilinguality (adding more languages degrades per-language quality) | Increase model capacity or use language-specific adapters |

---

## GROUP C: EXAM B TOPICS — Single Appearance

---

### TOPIC 12: FASTTEXT VS WORD2VEC (Exam B — 1P)

> **ASKED ON EXAM** — Exam B only (1P). A quick comparison question.

#### What Is This About?

FastText (Bojanowski et al., 2017) is an extension of Word2Vec that represents words using **character n-grams** in addition to the whole word. The word "running" would be represented by its own embedding PLUS the embeddings of character n-grams like "run", "unn", "nni", "nin", "ing".

#### The Exam Question (Verbatim)

**Exam B, Task 7c (1P):**

> What is a key advantage of FastText over Word2Vec? (1 P)

#### Exam-Ready Answer

> FastText can handle **out-of-vocabulary (OOV) words** because it represents words as the sum of their character n-gram embeddings. Even for words not seen during training, FastText can produce meaningful embeddings by composing their character n-grams. Word2Vec can only produce embeddings for words in its training vocabulary.

---

### TOPIC 13: ZERO-SHOT VS FEW-SHOT PROMPTING (Exam B — 1P)

> **ASKED ON EXAM** — Exam B only (1P). Related to in-context learning (Topic 9) and chain-of-thought (Phase 3 Topic 12).

#### The Exam Question (Verbatim)

**Exam B, Task 7l (1P):**

> Explain the difference between zero-shot and few-shot prompting. (1 P)

#### Exam-Ready Answer

> In **zero-shot prompting**, the model receives only a task description with no examples — it must infer what to do from the instruction alone (e.g., "Translate to French: The cat is on the mat").
>
> In **few-shot prompting**, the model is given a small number of input-output examples in the prompt before the actual query, allowing it to learn the task pattern from demonstrations (e.g., showing 3 English→French translation pairs, then asking for a 4th). No weight updates occur in either case.

---

## GROUP D: EXAM A TOPICS — Lowest Priority

These topics appeared only on Exam A (the oldest format, 50P/90min). HMM, Viterbi, POS tagging, and CFG/CKY have been **dropped** from recent exams. However, a few concepts (perplexity, generative vs discriminative) are general enough that they could resurface as 1P theory questions.

**Study these only if you have time after mastering everything above.**

---

### TOPIC 14: PERPLEXITY (Exam A — 1P)

> **ASKED ON EXAM** — Exam A only. A fundamental language model metric.

#### The Exam Question (Verbatim)

**Exam A:**

> What is perplexity? Is high perplexity good or bad?

#### Exam-Ready Answer

> Perplexity measures how well a language model predicts a sequence of words. It can be interpreted as the **average number of equally likely words** the model considers at each step (the "branching factor"). **Lower perplexity is better** — it means the model is more confident and assigns higher probabilities to the correct words.

#### The Formula (If Asked)

$$\text{Perplexity} = 2^{H(p)} = 2^{-\frac{1}{N}\sum_{i=1}^{N} \log_2 P(w_i | w_1, \ldots, w_{i-1})}$$

Or equivalently: $\text{Perplexity} = \exp(H)$ when using natural log.

**Connection to cross entropy:** Perplexity is $2^{\text{cross entropy}}$ (or $e^{\text{cross entropy}}$ with natural log). Lower cross entropy → lower perplexity → better model.

---

### TOPIC 15: GENERATIVE VS DISCRIMINATIVE CLASSIFIERS (Exam A — 1P)

> **ASKED ON EXAM** — Exam A only.

#### The Exam Question (Verbatim)

**Exam A:**

> What is the difference between generative and discriminative classifiers? Name one example of each.

#### Exam-Ready Answer

> **Generative classifiers** model the joint probability $P(X, Y)$ or equivalently $P(X|Y) \cdot P(Y)$ — they model how the data is generated for each class. Example: **Naive Bayes**.
>
> **Discriminative classifiers** directly model the decision boundary $P(Y|X)$ — they focus on distinguishing between classes without modeling the data generation process. Example: **logistic regression** (or SVM).

---

### TOPIC 16: NAIVE BAYES ASSUMPTIONS (Exam A — 1P)

> **ASKED ON EXAM** — Exam A only. Unlikely to return in the current format but good general knowledge.

#### Exam-Ready Answer

> Naive Bayes assumes that all features (words) are **conditionally independent** given the class label — the "naive" assumption. Despite being unrealistic (words in a document are clearly not independent), it often works well in practice for text classification. Naive Bayes is a **generative** classifier.

---

## EXAM STRATEGY AND TIME MANAGEMENT

### Overall Approach

**120 minutes. 60 points. 8 tasks.** That's 2 minutes per point.

| Task Type | Estimated Points | Time Budget | Strategy |
|-----------|-----------------|-------------|----------|
| Computational (Tasks 1-7) | ~40P | ~80 min | Show ALL work. Formula = free 1P. |
| Theory (Task 8) | ~20P | ~30 min | 1-3 sentences per question. Never leave blank. |
| Review | — | ~10 min | Check arithmetic. Fill any blanks. |

### Task-by-Task Strategy

**Tasks 1-2 (ROUGE + BPE) — ~11P, ~22 min:**
These are purely mechanical. Extract bigrams, count pairs, apply merge rules. The hardest part is not making arithmetic mistakes. Work carefully through each step and show your tables.

**Tasks 3-4 (Temperature + Cross Entropy) — ~10P, ~20 min:**
Temperature: fill in $T=0$ (argmax) and $T=\infty$ (uniform), write the formula. Cross entropy: $-\log(P(\text{correct}))$. Quick calculations once you know the formulas.

**Task 5 (Cosine Similarity) — ~7P, ~14 min:**
Three pairs = three calculations. Reuse magnitudes across pairs to save time. Don't forget the interpretation and value range sub-questions.

**Task 6 (Scaling) — ~6P, ~12 min:**
Six fill-in-the-blank statements. Know the three rules: attention is $O(n^2)$, layers are linear, data doesn't change architecture. Quick if you know the patterns.

**Task 7 (Architecture) — ~6P, ~12 min:**
Label 5 components + identify model type. Memorize: Multi-Head Attention, FFN, Token Embedding, Tokenizer, Residual Connection. Classifier head = encoder-only.

**Task 8 (Theory) — ~20P, ~30 min:**
13 sub-questions, ~2.3 min each. Write 1-3 sentences per question. Never leave blank — even a partial answer can earn points. Start with topics you're most confident about.

### Partial Credit Rules

- **"Give the formula" (1P):** Write the formula even if you can't finish the calculation. This is free.
- **"Interpret the result" (1-2P):** A generic correct statement earns points. "Higher cosine similarity indicates the words are more semantically similar" always works.
- **Theory 1P questions:** Even naming the concept earns the point. "Chain-of-thought prompting" is worth 1P by itself.
- **Computational mistakes:** If your final number is wrong but your formula and setup are correct, you still earn most of the points. Always show your work.

### What to Do If You're Stuck

1. **Write the formula** — even if you can't compute, the formula alone gets partial credit
2. **Name the concept** — for theory questions, the correct term earns points
3. **Write something related** — never leave blank. A vague but relevant answer beats an empty space
4. **Move on** — don't spend 15 minutes on a 2P question. Get the easy points first, come back later

### Calculator Tips

You're allowed a non-programmable calculator. Pre-check these:
- $\sqrt{0.75} = 0.866$, $\sqrt{0.50} = 0.707$, $\sqrt{0.18} = 0.424$ (cosine similarity)
- $\log(3) \approx 0.477$, $\log(2) \approx 0.301$, $\log(1.5) \approx 0.176$ (TF-IDF with $\log_{10}$)
- $\ln(4) \approx 1.386$, $\ln(0.25) \approx -1.386$ (cross entropy)

---

## MOCK EXAM: WHAT TO EXPECT

Based on all 4 past exams, here is the most likely exam structure:

### Predicted Exam Layout

| Task | Most Likely Topic | Points | Confidence |
|------|------------------|--------|------------|
| 1 | ROUGE-2 Recall | 5P | Very high (3/4 exams) |
| 2 | BPE with UNK | 6P | Very high (3/4 exams) |
| 3 | Temperature / Sampling OR TF-IDF | 6P | High |
| 4 | Cross Entropy OR Greedy/Beam | 4-6P | Medium |
| 5 | Cosine Similarity | 7P | Very high (4/4 exams) |
| 6 | Transformer Scaling OR Parameter Count | 4-6P | Medium |
| 7 | Model Architecture Diagram | 6P | High (newest trend) |
| 8 | Theory Questions | 20P | Guaranteed (4/4 exams) |

### Theory Questions: Most Likely Subset

The theory section has ~13 sub-questions. Based on frequency, expect this distribution:

| Source | Topics | Est. Questions |
|--------|--------|---------------|
| Phase 3 topics (2+ exams) | Supervised/unsupervised, embeddings, SGNS, transformers, decoding, etc. | 7-8 questions |
| Phase 4 Group A (Exam D) | Transfer learning, parameter/hyperparameter, GPT-3, RLHF, etc. | 3-4 questions |
| New/rotating topics | Something from lectures not yet tested | 1-2 questions |

### Your Point Target

| Phase | Topics | Expected Points | Status After |
|-------|--------|----------------|-------------|
| Phase 1 | Cosine, ROUGE, BPE, TF-IDF | ~20P | 20P |
| Phase 2 | Temperature, Cross Entropy, Scaling, Architecture | ~18P | 38P |
| Phase 3 | High-priority theory | ~12P | 50P |
| Phase 4 | Medium-priority theory + strategy | ~6P | 56P |
| **Total** | | **~56P / 60P** | |

With thorough preparation of Phases 1-3, you're already at 50P — a strong pass. Phase 4 adds the safety margin.

---

## SUMMARY: PHASE 4 AT A GLANCE

### Group A: Exam D One-Timers (Official Answers)

| # | Topic | Points | Core Answer |
|---|-------|--------|-------------|
| 1 | GPT-3 training | 2P | Web text (Common Crawl etc.) + next-token prediction |
| 2 | When RL is used | 1P | RLHF stage, after supervised fine-tuning |
| 3 | Transfer learning | 1P | Pre-train on general data, adapt to specific task |
| 4 | Parameter vs hyperparameter | 2P | Learned during training vs set before training |
| 5 | Imbalanced data | 2P | Over/undersampling + weighted loss |
| 6 | Embedding layer | 1P | Converts token IDs to dense vectors |
| 7 | Tokenizer metric | 1P | Fertility (tokens per word) |

### Group B: Exam C One-Timers

| # | Topic | Core Answer |
|---|-------|-------------|
| 8 | LLM Agents | LLM + tools, proactive, Thought-Action-Observation cycle |
| 9 | In-context learning | Learning from prompt examples, no weight updates, = few-shot |
| 10 | BERT differences | Bidirectional + MLM; drawback: can't generate text |
| 11 | Multilingual LMs | Train on many languages; problem: data imbalance |

### Group C: Exam B One-Timers

| # | Topic | Core Answer |
|---|-------|-------------|
| 12 | FastText vs Word2Vec | Character n-grams → handles OOV words |
| 13 | Zero-shot vs few-shot | No examples vs examples in prompt |

### Group D: Exam A (Lowest Priority)

| # | Topic | Core Answer |
|---|-------|-------------|
| 14 | Perplexity | Branching factor; lower = better |
| 15 | Generative vs discriminative | P(X,Y) vs P(Y|X); Naive Bayes vs logistic regression |
| 16 | Naive Bayes | Conditional independence assumption; generative |

---

## ACTIVE RECALL QUIZ

**Q1 (2P):** What training data and training objective were used for GPT-3?

**Q2 (1P):** At what stage of LLM training is reinforcement learning used?

**Q3 (1P):** What is transfer learning?

**Q4 (2P):** What's the difference between a parameter and a hyperparameter? Give one example of each for an LLM.

**Q5 (2P):** Name 2 ways to deal with highly imbalanced data in NLP classification.

**Q6 (1P):** What does the embedding layer of an LLM do?

**Q7 (1P):** Which metric compares tokenizer efficiency? What does a lower value mean?

**Q8 (2P):** What are LLM agents? How do they differ from regular LLMs?

**Q9 (1P):** What is in-context learning and which prompting method does it fall under?

**Q10 (2P):** How is BERT different from GPT? Name one drawback of BERT.

**Q11 (1P):** What is a key advantage of FastText over Word2Vec?

**Q12 (1P):** What is the difference between zero-shot and few-shot prompting?

**Q13 (1P):** What is perplexity? Is lower or higher better?

---

### Quiz Answers

**A1:** GPT-3 was trained on large-scale web text data (Common Crawl, WebText, books, Wikipedia — over 600GB). The training objective was autoregressive language modeling (next-token prediction) — predict the next token given all previous tokens.

**A2:** RL is used during the **RLHF stage** (Reinforcement Learning from Human Feedback), which occurs **after supervised fine-tuning / instruction tuning**.

**A3:** Transfer learning is pre-training a model on a large general corpus, then adapting it to a different but related downstream task, leveraging the knowledge from pre-training.

**A4:** A **parameter** is a learnable weight optimized during training (e.g., attention weights). A **hyperparameter** is a setting chosen before training that isn't learned (e.g., learning rate, number of layers).

**A5:** (1) Oversampling the minority class or undersampling the majority class. (2) Using class-weighted loss functions that penalize misclassification of the minority class more heavily.

**A6:** The embedding layer converts discrete token IDs into continuous dense vector representations that the neural network can process. It's a lookup table: token index → embedding vector.

**A7:** **Fertility** — the average number of tokens per word. Lower fertility means more efficient tokenization (fewer tokens to represent the same text).

**A8:** An LLM agent uses an LLM as its core reasoning engine and can interact with its environment through tools (web search, code execution, APIs). Unlike regular LLMs which are reactive (just respond to inputs), agents are **proactive** — they plan, execute actions, and observe results in a Thought-Action-Observation cycle.

**A9:** In-context learning is the ability to learn a new task from examples in the prompt, without gradient updates. It falls under **few-shot prompting**.

**A10:** BERT is **bidirectional** (attends to both left and right context) and uses **Masked Language Modeling** (predicts masked tokens). GPT is **unidirectional** (left-to-right) and uses **next-token prediction**. Drawback: BERT **cannot generate text** — it's an encoder designed for analysis tasks, not generation.

**A11:** FastText can handle **out-of-vocabulary words** by representing words as sums of character n-gram embeddings. Word2Vec can only embed words seen during training.

**A12:** **Zero-shot:** model receives only a task description, no examples. **Few-shot:** model receives a few input-output examples in the prompt before the query. Neither involves weight updates.

**A13:** Perplexity measures how well a language model predicts text — it's the average branching factor (how many equally likely words the model considers). **Lower perplexity is better** (model is more confident/accurate).
