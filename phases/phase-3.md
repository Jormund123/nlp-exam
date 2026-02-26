# Phase 3: Theory Questions — High Priority (~12P)

The theory section is **always 20P** across ~13 short-answer questions (1-2P each). This phase covers the topics that appeared on **2 or more past exams** — these are near-guaranteed to show up again. Master these and you lock in ~12P of the theory section before even looking at the rest.

**How theory scoring works:** Each sub-question is graded independently. A correct 1-sentence definition earns full marks. You don't need essays — you need the **right terminology in 1-3 sentences**.

---

## TOPIC 1: SUPERVISED VS UNSUPERVISED LEARNING (3/4 EXAMS)

> **ASKED ON EXAM** — Exam A, Exam B (1P), Exam D March 2025 (1P). Appeared on 3 out of 4 exams — the single most repeated theory question. This is 1 free point every time.

### What Is This About?

Machine learning comes in two main flavors based on whether you have **labeled training data** or not. This distinction is fundamental to all of ML, and the exam tests whether you can clearly state the difference.

- **Supervised learning:** You give the model input-output pairs and say "learn the mapping." The model sees examples with correct answers (labels) and learns to predict those answers.
- **Unsupervised learning:** You give the model only inputs — no correct answers. The model must discover structure, patterns, or groupings on its own.

### The Exam Questions (Verbatim)

**Exam D, Task 8k (1P):**

> What is the main difference between supervised and unsupervised learning? (1P)

**Exam B, Task 7k (1P):**

> What is the main difference between supervised and unsupervised learning? (1P)

**Exam A:**

> What is the difference between supervised and unsupervised machine learning approaches?

All three exams asked this with nearly identical wording.

### Exam-Ready Answer (Write This on Paper)

> In **supervised learning**, the training data includes labels (target outputs), and the model learns to predict these labels from inputs. In **unsupervised learning**, the model works with unlabeled data and must discover patterns or structure on its own without ground truth labels.

**Examples to add if space permits:**
- Supervised: sentiment classification (input = review, label = positive/negative)
- Unsupervised: clustering documents by topic (no labels given)

### Why 1P is Free

The question is always worth exactly 1P. The wording is always nearly identical. Memorize the 2-sentence answer above and you'll never lose this point.

---

## TOPIC 2: WORD EMBEDDINGS BENEFIT OVER SPARSE VECTORS (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (1P), Exam D March 2025 (1P). Identical question wording both times. Very likely to recur.

### What Is This About?

Before neural NLP, words were represented as **sparse vectors** — for example, a one-hot vector of size 50,000 (one entry per word in the vocabulary), where only one entry is 1 and the rest are 0. Or a word-count vector from a term-document matrix.

The problem: these vectors are **huge** (dimension = vocabulary size), **mostly zeros**, and **don't capture meaning** — "cat" and "kitten" have completely unrelated vectors even though they mean similar things.

**Word embeddings** (Word2Vec, GloVe, FastText) replaced sparse vectors with **dense, low-dimensional** vectors (50-300 dimensions) learned from data. In these embeddings, words with similar meanings have similar vectors — "cat" and "kitten" point in roughly the same direction.

### The Exam Questions (Verbatim)

**Exam D, Task 8l (1P):**

> What is a key benefit of word embeddings over sparse word count vectors that preceded them? (1P)

**Exam B, Task 7b (1P):**

> What is a key benefit of word embeddings over sparse word count vectors that preceded them? (1P)

Identical question. Word for word.

### Exam-Ready Answer

> Word embeddings are **dense, low-dimensional** representations that **capture semantic similarity** — words used in similar contexts have similar vectors. Unlike sparse count vectors, which are high-dimensional and treat every word as equally different, embeddings enable better generalization and capture meaningful word relationships.

### Key Points to Hit

- **Dense** (not sparse/mostly-zero)
- **Low-dimensional** (50-300 dims, not 50,000)
- **Capture semantic similarity** (similar words → similar vectors)
- **Better generalization** for downstream ML tasks

---

## TOPIC 3: SGNS VS CBOW — Word2Vec (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (2P), Exam D March 2025 (2P). Identical question wording both times. Worth 2P — needs a more detailed answer.

### What Is This About?

Word2Vec is a method for learning word embeddings. It has two training variants that learn from different "directions":

- **CBOW (Continuous Bag of Words):** Given the surrounding context words, predict the center word. Example: given "The ___ sat on", predict "cat."
- **Skip-Gram:** Given the center word, predict the surrounding context words. Example: given "cat", predict "The", "sat", "on."

**SGNS** (Skip-Gram with Negative Sampling) is the most commonly used variant. "Negative sampling" is a training trick — instead of computing probabilities over the entire vocabulary (expensive), it samples a few "negative" (random wrong) words and trains the model to distinguish the real context words from these negatives.

### The Exam Questions (Verbatim)

**Exam D, Task 8e (2P):**

> Explain the main goal of SGNS - Skip n-grams with Negative Sampling (as opposed to CBOW) when training the Word2Vec embeddings. (2P)

**Exam B, Task 7d (2P):**

> Explain the main goal of SGNS - Skip Ngrams with Negative Sampling (as opposed to CBOW) when training the Word2Vec embeddings. (2 P)

Identical question. Worth 2P both times.

### Exam-Ready Answer

> **SGNS (Skip-Gram with Negative Sampling)** aims to predict the **context words given a target/center word** — the opposite of CBOW, which predicts the target word from context words. SGNS uses **negative sampling** to make training efficient: instead of computing the softmax over the entire vocabulary, it samples a few random "negative" words and trains the model to distinguish real context words from these negative examples.

### How to Earn Both Points

- **1P** for explaining the Skip-Gram direction (predict context from center word, opposite of CBOW)
- **1P** for explaining negative sampling (efficient training by sampling negatives instead of full softmax)

Make sure to mention BOTH aspects — the prediction direction AND the negative sampling trick.

---

## TOPIC 4: RNN ARCHITECTURES (2/4 EXAMS)

> **ASKED ON EXAM** — Exam A, Exam B (2P). RNNs are older technology but the architectural variants are still tested.

### What Is This About?

Recurrent Neural Networks (RNNs) process sequences by maintaining a hidden state that gets updated at each time step. The key flexibility of RNNs is that inputs and outputs can have different lengths, giving rise to several architecture variants:

| Architecture | Input → Output | Example Task |
|-------------|---------------|-------------|
| **One-to-Many** | Single input → sequence output | Image captioning (image → sentence) |
| **Many-to-One** | Sequence input → single output | Sentiment analysis (sentence → label) |
| **Many-to-Many** | Sequence → sequence | Machine translation (English → German) |

### The Exam Questions (Verbatim)

**Exam B, Task 7e (2P):**

> Describe 3 types of RNN sequence modeling architectures and give one application for each. (2 P)

**Exam A:**

> Recurrent neural networks can appear in many architecture variants: one to many, many to many, many to one. Choose one variant and explain for which example task you would use it.

### Exam-Ready Answer

> Three types of RNN architectures:
>
> 1. **One-to-Many:** A single input produces a sequence output. Example: **image captioning** — one image in, a sentence of words out.
> 2. **Many-to-One:** A sequence input produces a single output. Example: **sentiment analysis** — a sentence in, a positive/negative label out.
> 3. **Many-to-Many:** A sequence input produces a sequence output. Example: **machine translation** — an English sentence in, a German sentence out.

### Extra Detail (If They Ask for More)

- The **Many-to-Many** variant comes in two forms: (1) encoder-decoder (input fully consumed before output starts — used in translation), and (2) synchronized (output at each step — used in named entity recognition).
- The core RNN update: $h_t = \text{RNN}(x_t, h_{t-1})$ — the hidden state at time $t$ depends on the current input and the previous hidden state.
- **Vanishing gradient problem:** When training on long sequences, gradients can shrink exponentially, making it hard to learn long-range dependencies. Solution: LSTM (Long Short-Term Memory) cells with gating mechanisms.

---

## TOPIC 5: TRANSFORMER ADVANTAGES OVER RNN (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (2P), Exam C. The exam asks for "at least 2 key insights." This is about understanding WHY transformers replaced RNNs.

### What Is This About?

The transformer architecture (Vaswani et al., 2017) replaced RNNs as the dominant architecture in NLP. The exam asks you to explain WHY — what makes transformers fundamentally better?

The two core advantages both stem from the **self-attention mechanism**, which replaces the sequential recurrence of RNNs.

### The Exam Questions (Verbatim)

**Exam B, Task 7f (2P):**

> Explain which key insights (at least 2) give the transformer architecture the biggest advantage over an RNN. (2 P)

**Exam C, Task 8g:**

> Explain which key insights (at least 2) give the transformer architecture the biggest advantage over an RNN.

Identical wording on both exams.

### Exam-Ready Answer

> Two key advantages of transformers over RNNs:
>
> 1. **Self-attention captures long-range dependencies directly.** In an RNN, information from early tokens must pass through every intermediate hidden state to reach later tokens — this causes the vanishing gradient problem. In a transformer, self-attention allows every token to attend to every other token directly, regardless of distance.
>
> 2. **Parallelization.** RNNs process tokens sequentially — each step depends on the previous step, so they cannot be parallelized. Transformers process all tokens in parallel during training (via matrix multiplication in self-attention), making them much faster to train on modern GPUs.

### Additional Advantages (If You Want a Third)

- **Easier to optimize** — residual connections and layer normalization help gradients flow, avoiding vanishing/exploding gradient issues
- **Scales well** to many layers and parameters (modern LLMs have billions of parameters)
- **No information bottleneck** — RNNs compress the entire input into a fixed-size hidden state; transformers maintain representations for every position

---

## TOPIC 6: MASKED SELF-ATTENTION + POSITIONAL ENCODING (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (2P), Exam C. The exam asks what "design problems" these two components solve. This tests architectural understanding.

### What Is This About?

The transformer architecture has two "problems" that don't exist in RNNs, and it needs special components to solve them:

**Problem 1: No notion of order.**
RNNs inherently know which word comes first, second, third — because they process tokens one at a time in sequence. Transformers process all tokens in parallel. But "The cat ate the fish" and "The fish ate the cat" contain the exact same tokens — without position information, the transformer can't tell them apart.

**Solution: Positional encoding.** We add a position-dependent vector to each token's embedding before feeding it into the transformer. This injects sequence order information. The original transformer uses sine/cosine functions of different frequencies:

$$PE_{(pos, 2i)} = \sin\!\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right), \qquad PE_{(pos, 2i+1)} = \cos\!\left(\frac{pos}{10000^{2i/d_{\text{model}}}}\right)$$

**Problem 2: Data leakage during generation.**
When training a language model to predict the next word, the model shouldn't be able to "see" the future words. But self-attention lets every token attend to every other token — including future ones. That's cheating.

**Solution: Masked self-attention.** We apply a mask that sets attention scores to $-\infty$ for all future positions, so after softmax they become 0. The model can only attend to previous tokens and itself.

### The Exam Questions (Verbatim)

**Exam B, Task 7g (2P):**

> Which design problem do we solve by adding 'Masked self-attention' and 'Positional encodings' in transformer architecture? (2 P)

**Exam C, Task 8h:**

> Which design problem do we solve by adding 'Masked self-attention' and 'Positional encodings' in transformer architecture?

Identical wording.

### Exam-Ready Answer

> **Masked self-attention** solves the problem of **data leakage in autoregressive generation**: it prevents the decoder from attending to future tokens, ensuring the model can only use information from previous positions when predicting the next token.
>
> **Positional encodings** solve the problem of **missing word order information**: since transformers process all tokens in parallel (unlike RNNs which process sequentially), they have no inherent notion of token position. Positional encodings inject sequence order so the model can distinguish different orderings of the same tokens.

### How to Earn Both Points

- **1P** for masked self-attention explanation (prevents seeing future tokens)
- **1P** for positional encoding explanation (injects word order information)

---

## TOPIC 7: SUB-WORD TOKENIZATION METHODS (2/4 EXAMS)

> **ASKED ON EXAM** — Exam C, Exam D March 2025 (2P). The exam asks you to name alternatives to subword tokenization and explain why subword is better.

### What Is This About?

Before a language model can process text, it must split text into **tokens** — the basic units it works with. There are three main approaches:

| Method | How it works | Problem |
|--------|------------|---------|
| **Word-level** | Split on spaces/punctuation: "cats" → ["cats"] | Huge vocabulary; can't handle unseen words ("unfriendliest") |
| **Character-level** | Split into letters: "cats" → ["c","a","t","s"] | Tiny vocabulary but very long sequences; individual characters carry little meaning |
| **Sub-word** (BPE, WordPiece, SentencePiece) | Split into meaningful pieces: "unfriendliest" → ["un","friend","li","est"] | Best of both worlds |

### The Exam Questions (Verbatim)

**Exam D, Task 8a (2P):**

> Name 2 alternatives to subword tokenization. What are the main advantages of subword tokenization over these? (2P)

**Exam C, Task 8e:**

> What is sub-word tokenization? Name other methods too.

### Exam-Ready Answer

> Two alternatives to subword tokenization are **word-level tokenization** and **character-level tokenization**.
>
> Subword tokenization has key advantages over both:
> - Over **word-level:** It handles **out-of-vocabulary (OOV) words** by breaking unknown words into known sub-word units, and it keeps the vocabulary size manageable.
> - Over **character-level:** It preserves **meaningful units** (morphemes like "un-", "friend", "-ly") rather than meaningless individual characters, and produces shorter token sequences.
>
> Subword tokenization balances vocabulary size with the ability to represent any word — common words stay whole, rare words split into meaningful pieces.

### Sub-word Methods to Know

| Method | Used by | Key idea |
|--------|---------|----------|
| **BPE** (Byte Pair Encoding) | GPT, LLaMA | Iteratively merge most frequent character pairs |
| **WordPiece** | BERT | Similar to BPE but uses likelihood-based merging |
| **SentencePiece / Unigram LM** | Gemini, T5 | Probabilistic model, starts large and prunes |

---

## TOPIC 8: STOCHASTIC DECODING STRATEGIES (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (1P), Exam D March 2025 (2P). Exam D raised the stakes: name TWO strategies and explain them. Temperature is covered computationally in Phase 2 — here we cover the theory side.

### What Is This About?

When a language model generates text, it outputs a probability distribution over possible next tokens. **Decoding strategies** determine how you pick the next token from that distribution.

**Deterministic strategies** (covered in Phase 2) always pick the same token:
- Greedy search: always pick the highest probability token
- Beam search: keep top-k candidates by cumulative probability

**Stochastic strategies** introduce randomness — they **sample** from the distribution, so the output can be different each time. This produces more natural, diverse, and creative text.

### The Exam Questions (Verbatim)

**Exam D, Task 8g (2P):**

> Which stochastic decoding strategies do you know? Name at least two and briefly explain them. (2P)

**Exam B, Task 7i (1P):**

> Which stochastic decoding strategies do you know? (Name at least one)(1 P)

### Exam-Ready Answer (Name Two + Explain)

> Two stochastic decoding strategies:
>
> 1. **Top-k sampling:** Sample from only the $k$ most probable next tokens (all others get probability 0). The probability mass is redistributed among the top $k$ tokens. Example: with $k=50$, only the 50 most likely tokens are candidates.
>
> 2. **Nucleus / Top-p sampling:** Sample from the smallest set of tokens whose cumulative probability exceeds a threshold $p$. Unlike top-k (which uses a fixed number of candidates), top-p dynamically adjusts how many tokens are considered — more candidates when the model is uncertain, fewer when it's confident.

### Additional Strategies (If Asked for More)

- **Temperature sampling:** Adjust the probability distribution by dividing logits by temperature $T$ before softmax. Higher $T$ = flatter distribution (more random), lower $T$ = sharper (more deterministic).
- **Typical sampling:** Sample tokens whose information content (surprise) is close to the expected information content of the distribution.

### Key Details

- Top-k with $k=1$ is equivalent to greedy search
- Top-p with $p=1.0$ considers all tokens (regular sampling)
- Top-p was the default decoding strategy in GPT models for many years
- The motivation for stochastic decoding: "Humans typically use words that have low probability. Beam search mostly outputs words with high probability." Stochastic methods produce more human-like text.

---

## TOPIC 9: TEMPERATURE PARAMETER — THEORY (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (2P), Exam C. This is the THEORY question about temperature — what it does and what its values mean. The COMPUTATION was covered in Phase 2.

### What Is This About?

Temperature is a parameter that controls the randomness of text generation. Phase 2 covered the math ($T=0$, $T=\infty$, the formula). Here we cover the conceptual/theory question that Exam B and C asked.

### The Exam Questions (Verbatim)

**Exam B, Task 7j (2P):**

> What is the temperature parameter good for and what's the meaning of its value? (2 P)

**Exam C, Task 8i:**

> What is the temperature parameter good for and what's the meaning of its value?

Identical wording.

### Exam-Ready Answer

> The temperature parameter **controls the randomness/creativity** of text generation by scaling the logits before the softmax function.
>
> - $T < 1$: Makes the distribution **sharper** — the model is more confident and deterministic, strongly favoring high-probability tokens. Output is more focused but less diverse.
> - $T = 1$: **Standard softmax** — no change to the distribution.
> - $T > 1$: Makes the distribution **flatter** — lower-probability tokens get a better chance. Output is more creative and diverse but potentially less coherent.
> - $T = 0$: Equivalent to **greedy decoding** — always picks the most likely token.
> - $T \to \infty$: **Uniform distribution** — all tokens equally likely (maximum randomness).

### Connection to Other Topics

This question overlaps with:
- **Stochastic decoding strategies** (Topic 8) — temperature is one such strategy
- **Temperature computation** (Phase 2, Topic 1) — the math side of the same concept

If you've mastered Phase 2's computation, the theory answer here is straightforward — just translate the math into words.

---

## TOPIC 10: INSTRUCTION TUNING (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (2P), Exam C. This is about what instruction tuning does and why it's useful.

### What Is This About?

After a large language model is pre-trained (on next-token prediction over billions of words), it can generate fluent text — but it doesn't necessarily follow instructions well. If you ask it "Summarize this article," it might just continue generating text in the style of the article rather than actually summarizing it.

**Instruction tuning** solves this by further training the model on a dataset of (instruction, desired output) pairs across many tasks. After instruction tuning, the model learns to follow natural language instructions — "translate this," "summarize that," "answer this question."

### The Exam Questions (Verbatim)

**Exam B, Task 7k (2P):**

> What is instruction tuning good for? (2 P)

**Exam C, Task 8j:**

> What is instruction tuning good for?

Identical wording.

### Exam-Ready Answer

> **Instruction tuning** is fine-tuning a pre-trained language model on a dataset of diverse (instruction, output) pairs so the model learns to **follow natural language instructions**. It improves the model's ability to generalize to new, unseen tasks described via instructions. For example, after instruction tuning, a model can correctly respond to "Summarize this text" or "Translate this to French" without task-specific fine-tuning for each task.

### Key Details

- Example: FLAN-T5 = T5 fine-tuned on 1,800+ instruction tasks
- Instruction tuning is a **form of fine-tuning** — it updates model weights
- It's different from prompting (which doesn't update weights)
- **Limitation:** Expensive to collect ground-truth instruction-response data
- It's the first step in the RLHF pipeline (instruction tuning → reward model → RL optimization)

---

## TOPIC 11: FINE-TUNING VS INSTRUCTION TUNING VS PROMPTING (2/4 EXAMS)

> **ASKED ON EXAM** — Exam B (2P), Exam C. The exam asks you to explain the difference between all three. This is a 2P compare-and-contrast question.

### What Is This About?

There are three main ways to get a pre-trained language model to perform a specific task. They differ in whether model weights are updated and what kind of data is used:

### The Exam Questions (Verbatim)

**Exam B, Task 7l (2P):**

> Explain the difference between model fine-tuning, instruction tuning, and prompting. (2 P)

**Exam C, Task 8k:**

> Explain the difference between model fine-tuning, instruction tuning, and prompting.

Identical wording.

### Exam-Ready Answer

> - **Fine-tuning:** Further training a pre-trained model on **task-specific labeled data**, updating model weights. The model is specialized for one task (e.g., fine-tuning on sentiment data for sentiment classification).
>
> - **Instruction tuning:** A special form of fine-tuning where the model is trained on **diverse instruction-response pairs** across many tasks. The model learns to follow instructions generally, not just one task. Weights are updated.
>
> - **Prompting:** Using a carefully crafted natural language input at **inference time** to elicit the desired behavior. **No weight updates** — the model is used as-is. Examples include zero-shot prompting ("Translate this to French: ...") and few-shot prompting (providing examples in the prompt).

### Quick Comparison Table

| Aspect | Fine-tuning | Instruction Tuning | Prompting |
|--------|------------|-------------------|-----------|
| Weights updated? | Yes | Yes | **No** |
| Training data | Task-specific labeled data | Diverse instruction-response pairs | None (examples in prompt) |
| Specialization | One specific task | Many tasks via instructions | Any task (but limited by prompt) |
| When to use | Best performance on a known task | General-purpose instruction following | When you can't/don't want to train |

---

## TOPIC 12: CHAIN-OF-THOUGHT PROMPTING (2/4 EXAMS)

> **ASKED ON EXAM** — Exam C, Exam D March 2025 (2P). Both exams use the exact trigger phrase "Let's think step by step."

### What Is This About?

Chain-of-thought (CoT) prompting is a technique where you ask the model to **show its reasoning** before giving a final answer. Instead of jumping straight to the answer, the model generates intermediate reasoning steps.

The simplest version: just add "Let's think step by step" to your prompt. This single phrase dramatically improves performance on reasoning tasks (math, logic, multi-step problems).

### The Exam Questions (Verbatim)

**Exam D, Task 8b (2P):**

> "Let's think step by step." What is the name of this prompting strategy? Name one of its advantages over zero-shot prompting. (2P)

**Exam C, Task 8d:**

> What is "Let's think step by step" learning, which prompting method it comes under?

### Exam-Ready Answer

> This is called **Chain-of-Thought (CoT) prompting**.
>
> **Advantage over zero-shot prompting:** It guides the model to break down complex reasoning tasks into intermediate steps, leading to significantly better performance on problems requiring multi-step reasoning (e.g., math, logic). Instead of jumping to an answer that might be wrong, the model "thinks through" the problem step by step.

### How to Earn Both Points on Exam D

- **1P** for naming the strategy: "Chain-of-Thought prompting" (or "CoT prompting")
- **1P** for stating an advantage: improves multi-step reasoning by generating intermediate steps

### Related Concepts

- **Zero-shot prompting:** Just ask the question directly, no examples, no chain-of-thought. Example: "What is 17 × 24?"
- **Few-shot prompting:** Provide a few examples in the prompt before asking the question.
- **Zero-shot CoT:** Add "Let's think step by step" without any examples — this is what the exam question describes.

---

## TOPIC 13: EXTRACTIVE VS ABSTRACTIVE SUMMARIZATION (2/4 EXAMS)

> **ASKED ON EXAM** — Exam A, Exam B (1P). A straightforward definition question worth 1P.

### What Is This About?

Text summarization can be done in two fundamentally different ways:

- **Extractive:** Pick the most important sentences from the original text and stitch them together. The summary contains only original sentences — nothing new is generated.
- **Abstractive:** Generate new sentences that capture the meaning of the original text. The summary may contain words and phrasings that don't appear in the original — like a human would write.

### The Exam Questions (Verbatim)

**Exam B, Task 7h (1P):**

> What is an extractive and abstractive summarization? (1 P)

**Exam A:**

> What is an extractive and abstractive summarization?

Identical wording.

### Exam-Ready Answer

> **Extractive summarization** selects and extracts key sentences directly from the original text — the summary contains only original sentences. **Abstractive summarization** generates new sentences that capture the main ideas, potentially using different words and phrasings than the original text.

### 1-Line Memory Aid

Extractive = **copy-paste** the best sentences. Abstractive = **rewrite** in your own words.

---

## SUMMARY: PHASE 3 AT A GLANCE

| # | Topic | Exams | Points | Core Answer (In One Line) |
|---|-------|-------|--------|--------------------------|
| 1 | Supervised vs unsupervised | A,B,D | 1P | Supervised = labeled data; unsupervised = no labels |
| 2 | Word embeddings benefit | B,D | 1P | Dense, low-dimensional, capture semantic similarity |
| 3 | SGNS vs CBOW | B,D | 2P | SGNS predicts context from center word + negative sampling |
| 4 | RNN architectures | A,B | 2P | One-to-many, many-to-one, many-to-many + examples |
| 5 | Transformer > RNN | B,C | 2P | Self-attention (long-range) + parallelization |
| 6 | Masked attention + Pos. enc. | B,C | 2P | No future peeking + inject word order |
| 7 | Sub-word tokenization | C,D | 2P | Alternatives: word-level, char-level. Advantage: handles OOV |
| 8 | Stochastic decoding | B,D | 2P | Top-k sampling + nucleus/top-p sampling |
| 9 | Temperature (theory) | B,C | 2P | Controls randomness: low=focused, high=random |
| 10 | Instruction tuning | B,C | 2P | Fine-tune on instruction-response pairs to follow instructions |
| 11 | FT vs IT vs prompting | B,C | 2P | FT=task weights, IT=instruction weights, prompting=no weights |
| 12 | Chain-of-thought | C,D | 2P | "Let's think step by step" → intermediate reasoning |
| 13 | Extractive vs abstractive | A,B | 1P | Extractive=select sentences, abstractive=generate new ones |

**Total if all appear: ~21P** — but only ~13 sub-questions fit in the 20P theory section, so expect a subset. If you know all 13 topics cold, you can answer any combination.

---

## ACTIVE RECALL QUIZ

Try these without looking back. Write your answer as you would on the exam paper.

**Q1 (1P):** What is the main difference between supervised and unsupervised learning?

**Q2 (1P):** Name one key benefit of word embeddings over sparse word count vectors.

**Q3 (2P):** Explain the main goal of SGNS as opposed to CBOW when training Word2Vec embeddings.

**Q4 (2P):** Name 3 RNN architecture types and give one application for each.

**Q5 (2P):** Give at least 2 key insights that make transformers better than RNNs.

**Q6 (2P):** Which design problems do masked self-attention and positional encodings solve?

**Q7 (2P):** Name 2 alternatives to subword tokenization and explain subword's advantage over them.

**Q8 (2P):** Name 2 stochastic decoding strategies and briefly explain each.

**Q9 (2P):** Explain what the temperature parameter does and what high vs low values mean.

**Q10 (2P):** Explain the difference between fine-tuning, instruction tuning, and prompting.

**Q11 (2P):** "Let's think step by step." What is this prompting strategy called? Name one advantage over zero-shot prompting.

**Q12 (1P):** What is the difference between extractive and abstractive summarization?

---

### Quiz Answers

**A1:** In supervised learning, the training data includes labels (target outputs), and the model learns to predict them. In unsupervised learning, the model works with unlabeled data and must discover patterns without ground truth.

**A2:** Word embeddings are dense, low-dimensional representations that capture semantic similarity — words used in similar contexts have similar vectors. Unlike sparse count vectors, they enable better generalization.

**A3:** SGNS predicts context words given a center/target word (opposite of CBOW, which predicts the target from context). It uses negative sampling to make training efficient by sampling random negative examples instead of computing the full softmax over the entire vocabulary.

**A4:**
1. **One-to-Many:** image captioning (one image → sentence)
2. **Many-to-One:** sentiment analysis (sentence → label)
3. **Many-to-Many:** machine translation (sentence → sentence)

**A5:** (1) **Self-attention captures long-range dependencies directly** — every token can attend to every other token without passing through intermediate states. (2) **Parallelization** — transformers process all tokens in parallel, unlike RNNs which are sequential.

**A6:** **Masked self-attention** prevents the decoder from attending to future tokens (no data leakage during autoregressive generation). **Positional encodings** inject word order information, since transformers have no inherent notion of sequence position (unlike RNNs which process sequentially).

**A7:** Two alternatives: **word-level tokenization** and **character-level tokenization**. Subword tokenization handles out-of-vocabulary words (unlike word-level) while preserving meaningful units and keeping sequences short (unlike character-level). It balances vocabulary size with representational power.

**A8:** (1) **Top-k sampling:** sample from only the $k$ most probable tokens, redistributing probability mass among them. (2) **Nucleus/Top-p sampling:** sample from the smallest set of tokens whose cumulative probability exceeds threshold $p$, dynamically adjusting the candidate set size.

**A9:** Temperature controls the randomness of generation by scaling logits before softmax. $T < 1$ makes the distribution sharper (more focused/deterministic). $T > 1$ makes it flatter (more random/creative). $T = 0$ is greedy decoding (always picks highest probability). $T \to \infty$ is uniform (all tokens equally likely).

**A10:** **Fine-tuning** updates model weights on task-specific labeled data, specializing the model for one task. **Instruction tuning** updates weights on diverse instruction-response pairs, teaching the model to follow instructions generally. **Prompting** uses a crafted input at inference time with no weight updates at all.

**A11:** This is **Chain-of-Thought (CoT) prompting**. Advantage over zero-shot: it guides the model to break down complex reasoning into intermediate steps, significantly improving accuracy on multi-step reasoning tasks.

**A12:** **Extractive summarization** selects key sentences directly from the original text. **Abstractive summarization** generates new sentences that capture the meaning, potentially using different words than the original.
