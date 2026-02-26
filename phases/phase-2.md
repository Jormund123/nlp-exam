# Phase 2: New Computational Tasks + Architecture (~22P)

These tasks appeared on the most recent exam (March 2025). They test deeper understanding of how language models work — how they generate text, how they're evaluated during training, how they scale, and what their architecture looks like.

---

## TOPIC 1: TEMPERATURE / SAMPLING (Exam D — 6P)

> **ASKED ON EXAM** — Exam D March 2025 (6P as a dedicated task). Temperature also appeared in Exam B and C theory questions (1-2P). This is clearly becoming a core exam topic.

### What Is Temperature Sampling?

When a language model generates text, it predicts a **probability distribution** over all possible next tokens. For example, after the prompt "The sky is", the model might output:

| Token   | Probability |
| ------- | ----------- |
| blue    | 0.50        |
| clear   | 0.25        |
| dark    | 0.15        |
| falling | 0.10        |

Now you need to **pick one token** from this distribution. How do you pick? That's the decoding strategy.

The simplest approach: always pick the most probable token ("blue"). This is **greedy decoding** — deterministic, always the same output.

But what if you want some creativity? What if you want the model to sometimes say "dark" or "clear" instead of always saying "blue"? That's where **temperature** comes in.

**Temperature** is a knob that controls **how random** the token selection is:

- **Low temperature** → The model becomes more **confident/focused** — it strongly prefers the highest-probability tokens
- **High temperature** → The model becomes more **random/creative** — it gives more equal chances to all tokens
- **Temperature = 1** → No change — use the probabilities as-is

### How Does Temperature Work Mathematically?

The model actually outputs raw scores called **logits** ($z_i$), not probabilities. Probabilities come from applying the **softmax** function to logits. Temperature modifies this softmax by dividing the logits by $T$ before applying softmax:

$$P_T(\text{token}_i) = \frac{e^{z_i / T}}{\sum_{j} e^{z_j / T}}$$

If you already have probabilities at $T=1$ (as in the exam), you can convert:

$$P_T(\text{token}_i) = \frac{P(\text{token}_i)^{1/T}}{\sum_{j} P(\text{token}_j)^{1/T}}$$

Both forms are equivalent. The exam accepts either.

### What Happens at Extreme Temperatures?

**At $T = 0$ (freezing cold):** The division $z_i / T$ makes the highest logit go to $+\infty$ and all others become negligible. Result: **all probability mass on the single most likely token**. This is equivalent to greedy decoding.

| Token | $P(T=1)$ | $P(T=0)$ |
| ----- | -------- | -------- |
| red   | 0.50     | **1.0**  |
| green | 0.25     | 0.0      |
| blue  | 0.15     | 0.0      |
| white | 0.10     | 0.0      |

**At $T \to \infty$ (infinitely hot):** The division $z_i / T$ makes all logits approach 0. Result: $e^0 = 1$ for every token, so **uniform distribution** — every token is equally likely.

| Token | $P(T=1)$ | $P(T=\infty)$ |
| ----- | -------- | ------------- |
| red   | 0.50     | **0.25**      |
| green | 0.25     | **0.25**      |
| blue  | 0.15     | **0.25**      |
| white | 0.10     | **0.25**      |

**At $T = 1$:** No change — standard softmax.

### What Does the Exam Ask You to Do?

The exam gives you a probability table at $T=1$ and asks you to:

1. Fill in the distribution at $T=0$ (what happens when you go fully deterministic?)
2. Fill in the distribution at $T=\infty$ (what happens when you go fully random?)
3. Write the formula for arbitrary temperature $T$

### Worked Example: Exam D (March 2025) — 6P

**The full exam question:**

> **Task 3: Sampling (6P)**
>
> My language model outputs the following probabilities for the next token at temperature T=1:
>
> | Token | Probability (T=1) | Probability (T=0) | Probability (T=infinity) |
> | ----- | ----------------- | ----------------- | ------------------------ |
> | red   | 0.5               |                   |                          |
> | green | 0.25              |                   |                          |
> | blue  | 0.15              |                   |                          |
> | white | 0.1               |                   |                          |
>
> a) What's the probability distribution over these 4 tokens if we sample with temperature T=0? (2P)
>
> b) What's the probability distribution over these 4 tokens if we sample with temperature T=infinity? (2P)
>
> c) Give the formula for the probability of sampling a given token if we sample with an arbitrary temperature T. (2P)

**Solution:**

**(a) Temperature $T = 0$ (2P):**

At $T=0$, sampling becomes deterministic (greedy). All probability goes to the token with the highest probability ("red" has 0.5, the highest):

| Token | $P(T=0)$ |
| ----- | -------- |
| red   | **1.0**  |
| green | 0.0      |
| blue  | 0.0      |
| white | 0.0      |

**(b) Temperature $T = \infty$ (2P):**

At $T=\infty$, all tokens become equally likely. With 4 tokens, each gets $\frac{1}{4}$:

| Token | $P(T=\infty)$ |
| ----- | ------------- |
| red   | **0.25**      |
| green | **0.25**      |
| blue  | **0.25**      |
| white | **0.25**      |

**(c) Formula for arbitrary $T$ (2P):**

$$P_T(\text{token}_i) = \frac{e^{z_i / T}}{\sum_{j} e^{z_j / T}}$$

where $z_i$ are the logits (raw model scores before softmax).

Equivalently, using probabilities at $T=1$:

$$P_T(\text{token}_i) = \frac{P(\text{token}_i)^{1/T}}{\sum_{j} P(\text{token}_j)^{1/T}}$$

### Summary Table: Temperature Behavior

| Temperature    | Distribution         | Behavior                          | Equivalent to          |
| -------------- | -------------------- | --------------------------------- | ---------------------- |
| $T = 0$        | Point mass on argmax | Deterministic, always same output | Greedy decoding        |
| $T < 1$        | Sharper/peakier      | More confident, less diverse      | —                      |
| $T = 1$        | Original softmax     | Standard sampling                 | —                      |
| $T > 1$        | Flatter              | More creative, more diverse       | —                      |
| $T \to \infty$ | Uniform              | Completely random                 | Random token selection |

### Traps and Mistakes

1. **At $T=0$, don't split probability among top tokens** — ALL probability goes to a single token. Even if two tokens tied at 0.5 each, you'd give one of them 1.0 (in practice, the implementation picks the first).
2. **At $T=\infty$, it's $\frac{1}{N}$ where $N$ is the number of tokens in the table** — not $\frac{1}{|\text{vocabulary}|}$. The exam is asking about these 4 specific tokens.
3. **The formula uses logits, not probabilities** — If the exam gives probabilities, you can use the $P^{1/T}$ form. If it gives logits, use $e^{z/T}$.

### Exam-Ready Checklist

- [ ] Understand what temperature controls (randomness/creativity of generation)
- [ ] Can fill in distributions at $T=0$ (argmax), $T=1$ (no change), $T=\infty$ (uniform)
- [ ] Can write the temperature-modified softmax formula
- [ ] Know both the logit form ($e^{z_i/T}$) and the probability form ($P_i^{1/T}$)

---

## TOPIC 2: CROSS ENTROPY LOSS (Exam D — 4P)

> **ASKED ON EXAM** — Exam D March 2025 (4P). First time tested. This is how language models are trained, so it's likely to recur.

### What Is Cross Entropy Loss?

When you train a language model, you show it a sentence and ask it to predict the next word. The model outputs a probability distribution over all possible tokens. Cross entropy loss measures **how wrong** the model's prediction was.

The core idea: if the correct answer is "green" and the model assigned high probability to "green," the loss is low (good prediction). If the model assigned low probability to "green," the loss is high (bad prediction).

### Why "Cross Entropy"?

It compares two distributions:

- The **true distribution** $y$: a one-hot vector (1 for the correct token, 0 for everything else)
- The **predicted distribution** $p$: the model's probability distribution over tokens

Cross entropy measures how "surprised" you'd be seeing the true answers if you believed the model's predictions.

### The Formula

The general cross entropy formula is:

$$H(y, p) = -\sum_{i} y_i \log(p_i)$$

where $y_i = 1$ for the correct token and $y_i = 0$ for all others.

Since $y$ is one-hot (only one $y_i = 1$), this simplifies dramatically:

$$\text{Loss} = -\log(P(\text{correct token}))$$

That's it. **Just take the negative log of the probability the model assigned to the correct answer.**

### Why Does This Make Sense?

| Model predicts           | $P(\text{correct})$ | $\text{Loss} = -\log(P)$   | Interpretation                       |
| ------------------------ | ------------------- | -------------------------- | ------------------------------------ |
| Very confident (correct) | 0.99                | $-\log(0.99) \approx 0.01$ | Low loss — great prediction          |
| Somewhat sure            | 0.50                | $-\log(0.50) \approx 0.69$ | Medium loss                          |
| Barely guessing          | 0.25                | $-\log(0.25) \approx 1.39$ | High loss                            |
| Almost wrong             | 0.01                | $-\log(0.01) \approx 4.61$ | Very high loss — terrible prediction |

The lower the probability assigned to the correct answer, the higher the penalty. And the penalty grows **logarithmically** — being very wrong is disproportionately punished.

### What Does the Exam Ask You to Do?

The exam gives you a probability table (from the temperature question) and a ground truth token. It asks:

1. Compute the cross entropy loss
2. Write the formula

### Worked Example: Exam D (March 2025) — 4P

**The full exam question:**

> **Task 4: Cross entropy (4P)**
>
> Using the table from Task 3, compute the cross entropy loss for T=1 if the ground truth answer is "green". Give the formula that you used.

The table from Task 3 gives us $P(\text{green}) = 0.25$ at $T=1$.

**Solution:**

**The formula** (general form):

$$H(y, p) = -\sum_{i} y_i \log(p_i)$$

Since the ground truth is one-hot ($y_{\text{green}} = 1$, all others $= 0$), this simplifies to:

$$\text{Loss} = -\log(P(\text{green}))$$

**The calculation:**

$$\text{Loss} = -\log(0.25) = -\log\!\left(\frac{1}{4}\right) = \log(4) \approx 1.386$$

(Using natural log. Any log base is acceptable — different bases just scale the loss by a constant factor.)

**Interpretation:** The model assigned only 25% probability to the correct answer "green," resulting in a loss of 1.386. If the model had been more confident (e.g., 90% for green), the loss would have been much lower ($-\log(0.9) \approx 0.105$).

### Key Facts

- **Cross entropy loss is always non-negative.** It equals 0 only when $P(\text{correct}) = 1$ (perfect prediction).
- **Log base doesn't matter** for the exam. Natural log ($\ln$) gives the answer in "nats." Base-2 log gives "bits." The exam accepts any base.
- **The formula simplifies to $-\log(P(\text{correct}))$** because the true distribution is one-hot. You don't need to sum over all tokens.

### Traps and Mistakes

1. **Forgetting the negative sign** — Cross entropy is $-\log(p)$, not $\log(p)$. Since $p < 1$, $\log(p)$ is negative, and the negative sign makes the loss positive.
2. **Using the wrong probability** — Use the probability at $T=1$ (the standard distribution), not at $T=0$ or $T=\infty$, unless the question specifies otherwise.
3. **Overcomplicating the sum** — Don't sum over all tokens. Since $y$ is one-hot, only one term survives: $-\log(P(\text{correct token}))$.

### Exam-Ready Checklist

- [ ] Understand what cross entropy loss measures (how wrong the model's prediction was)
- [ ] Can write the general formula: $H(y, p) = -\sum_i y_i \log(p_i)$
- [ ] Know the simplified form for one-hot: $\text{Loss} = -\log(P(\text{correct}))$
- [ ] Can compute $-\log(0.25) = \log(4) \approx 1.386$
- [ ] Know that lower loss = better prediction

---

## TOPIC 3: TRANSFORMER SCALING (Exam D — 6P)

> **ASKED ON EXAM** — Exam D March 2025 (6P). First time tested. This requires understanding what determines a model's size and speed.

### What Is This About?

A transformer model has two key costs:

- **Parameter size** — How much memory does the model take? This is determined by the architecture (number of layers, hidden dimension, vocabulary size, context length).
- **Computational cost (FLOPs)** — How many operations does it take to predict one token? This depends on the architecture AND the input length.

The exam asks: **what happens to each of these when you change one aspect of the model?**

### What Are the Key Components of a Transformer?

Before we can reason about scaling, we need to know what contributes to parameters and computation:

| Component                            | Parameters                                                                        | Computation per Token                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Embedding layer**                  | $V \times d_{\text{model}}$ (vocabulary × hidden dim)                             | Lookup only — negligible                                                |
| **Positional embedding**             | $L_{\text{max}} \times d_{\text{model}}$ (max context length × hidden dim)        | Lookup only — negligible                                                |
| **Self-attention (per layer)**       | $4 \times d_{\text{model}}^2$ (Q, K, V, and output projections)                   | $O(n^2 \times d_{\text{model}})$ — **quadratic in sequence length** $n$ |
| **Feed-forward network (per layer)** | $8 \times d_{\text{model}}^2$ (when $d_{\text{FFN}} = 4 \times d_{\text{model}}$) | $O(d_{\text{model}}^2)$ — linear in hidden dim                          |
| **Total per layer**                  | $12 \times d_{\text{model}}^2$                                                    | Dominated by attention if $n$ is large                                  |

The critical insight: **self-attention is $O(n^2)$ in sequence length.** This means doubling the context length **quadruples** the attention computation.

### Why $O(n^2)$?

In self-attention, every token attends to every other token. With $n$ tokens, that's $n \times n = n^2$ attention scores to compute. The formula:

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right) V$$

The $QK^T$ multiplication is the $n \times n$ matrix — that's where the quadratic cost comes from.

### What Does the Exam Ask You to Do?

The exam gives you 6 "complete the statement" blanks. For each, you need to reason about whether parameters or FLOPs change when you modify one aspect.

### Worked Example: Exam D (March 2025) — 6P

**The full exam question:**

> **Task 6: Scaling (6P)**
>
> Suppose we have a decoder-only vanilla transformer model with multi-headed self-attention, tied embeddings and a learned positional embedding. Complete the following statements, assuming no other changes are made in each case.
>
> a) If we double the context length and use it fully, the model's parameter size will **\_**
>
> b) If we double the context length and use it fully, the computational cost (in FLOPs) of predicting one token will **\_**
>
> c) If we double the number of transformer layers, the model's parameter size will **\_**
>
> d) If we double the number of transformer layers, the computational cost (in FLOPs) of predicting one token will **\_**
>
> e) If we double the amount of training data, the model's parameter size will **\_**
>
> f) If we double the amount of training data, the computational cost (in FLOPs) of predicting one token will **\_**

**Solution:**

**(a) Double context length → parameter size:**

> **Increase slightly / remain approximately the same.**

Only the positional embedding depends on context length ($L_{\text{max}} \times d_{\text{model}}$). This is typically less than 1% of total parameters. The attention weights, FFN weights, and token embeddings don't change.

**(b) Double context length → FLOPs per token:**

> **Approximately quadruple (4×).**

Self-attention is $O(n^2)$ in sequence length. Doubling $n$ makes attention cost $4\times$. Since attention dominates computation for long sequences, total FLOPs roughly quadruple.

**(c) Double transformer layers → parameter size:**

> **Approximately double.**

Each layer has $12 \times d_{\text{model}}^2$ parameters. Doubling the number of layers doubles this contribution. The embedding layers stay the same, but they're a small fraction of total params.

**(d) Double transformer layers → FLOPs per token:**

> **Approximately double.**

Each layer performs the same computation. Twice as many layers = twice as many operations per token.

**(e) Double training data → parameter size:**

> **Remain the same.**

Training data has zero effect on model architecture. Parameters are determined by the number of layers, hidden dimension, and vocabulary — not by how much data you train on.

**(f) Double training data → FLOPs per token prediction:**

> **Remain the same.**

Inference cost (predicting one token) depends only on the model architecture, not on how much data was used during training. (Note: training cost would double, but the question asks about predicting one token.)

### Summary Table

| What You Double    | Parameter Size | FLOPs (per token)   | Why                                                    |
| ------------------ | -------------- | ------------------- | ------------------------------------------------------ |
| Context length     | ~Same (≈ +1%)  | **~4×** (quadratic) | Attention is $O(n^2)$; only positional embeddings grow |
| Transformer layers | **~2×**        | **~2×**             | Each layer adds params and compute linearly            |
| Training data      | No change      | No change           | Architecture is fixed; data only affects training      |

### Traps and Mistakes

1. **Saying parameters double when context doubles** — No! Only positional embeddings grow, which are tiny compared to attention/FFN weights.
2. **Saying FLOPs double when context doubles** — No! Attention is quadratic ($n^2$), so doubling $n$ means $4\times$ FLOPs, not $2\times$.
3. **Confusing training cost with inference cost** — The question asks about "predicting one token" (inference). Doubling training data doubles training time but doesn't change how expensive a single prediction is.
4. **Forgetting "approximately"** — The answers are "approximately double/quadruple." Use hedge words because embeddings add a small constant.

### Exam-Ready Checklist

- [ ] Know that attention is $O(n^2)$ in sequence length (the key insight)
- [ ] Know that parameters come from: embeddings + (layers × per-layer weights)
- [ ] Know that training data doesn't affect model architecture or inference cost
- [ ] Can distinguish "parameter size" (memory) from "FLOPs" (computation speed)

---

## TOPIC 4: MODEL ARCHITECTURE DIAGRAM (Exam D — 6P)

> **ASKED ON EXAM** — Exam D March 2025 (6P). First time tested. You need to know the building blocks of a transformer by sight.

### What Is This About?

The exam shows you a **diagram of a transformer model** with certain components labeled A, B, C, D, E and asks you to name them. It also asks you to identify **what type of model** it is.

You don't need to build a transformer from scratch. You just need to recognize the standard building blocks when you see them in a diagram.

### The Building Blocks of a Transformer

A transformer is built by stacking the same block repeatedly. Each block has these components, from bottom to top:

```
Input tokens
    ↓
[D] Tokenizer — splits text into token IDs
    ↓
[C] Token Embedding — converts token IDs into vectors
    +
Positional Embedding — adds position information to vectors
    ↓
┌─────────────────────────────┐
│  [A] Multi-Head Self-Attention  │  ← each token attends to other tokens
│           ↓                      │
│  [E] Residual Connection + LayerNorm  │  ← add input back, normalize
│           ↓                      │
│  [B] Feed-Forward Network (FFN)  │  ← process each token independently
│           ↓                      │
│  Residual Connection + LayerNorm │
└─────────────────────────────┘
    ↓  (repeat N times)
Output head (e.g., classifier or next-token prediction)
```

### What Each Component Does

**[A] Multi-Head Self-Attention:**
Every token looks at every other token in the sequence to decide what's important. "Multi-head" means it does this multiple times in parallel, each head potentially learning different relationships (one head might track syntax, another semantics).

The formula:

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{QK^T}{\sqrt{d_k}}\right) V$$

**[B] Feed-Forward Network (FFN / MLP):**
After attention mixes information between tokens, each token is processed independently through a small neural network (typically 2 linear layers with a nonlinearity in between). This is where per-token computation happens.

**[C] Token Embedding (Input Embedding):**
A lookup table that converts each token ID (an integer) into a dense vector of dimension $d_{\text{model}}$. This is the input representation.

**[D] Tokenizer:**
The preprocessing step that splits raw text into token IDs. Not technically part of the model's neural network, but it's shown in the diagram. (The exam notes: "not all components shown are strictly part of the model.")

**[E] Residual Connection (Skip Connection / Add):**
The input to each sub-layer is added back to its output before normalization. This helps gradients flow during training and prevents degradation in deep networks:

$$x^{l*} = \text{LayerNorm}(x^l + \text{SubLayer}(x^l))$$

### How to Identify the Model Type

| If the diagram has...                                   | Model type                      | Examples                 |
| ------------------------------------------------------- | ------------------------------- | ------------------------ |
| **Classifier head on top** (classification layer)       | **Encoder-only transformer**    | BERT                     |
| **Next-token prediction head** (language model head)    | **Decoder-only transformer**    | GPT                      |
| **Two stacks** (encoder + decoder with cross-attention) | **Encoder-decoder transformer** | T5, original Transformer |
| **Masked self-attention** (causal mask, triangular)     | **Decoder** (or decoder-only)   | GPT                      |
| **Bidirectional attention** (no mask, full square)      | **Encoder** (or encoder-only)   | BERT                     |

### Worked Example: Exam D (March 2025) — 6P

**The full exam question:**

> **Task 7: Model architecture (6P)**
>
> a) Fill in the labels in the diagram to the right: (5P)
>
> A: **************\_\_\_\_**************
> B: **************\_\_\_\_**************
> C: **************\_\_\_\_**************
> D: **************\_\_\_\_**************
> E: **************\_\_\_\_**************
>
> b) What kind of model is this? Be specific, i.e., answer with more than one word. Note that not all components shown in the diagram are strictly part of the model. (1P)

**Solution (from official answers):**

**(a) Labels (5P):**

| Label | Answer                        | Also accepted        |
| ----- | ----------------------------- | -------------------- |
| A     | **Multi-Head Self-Attention** | Self-Attention, MHA  |
| B     | **Feed-Forward Network**      | FFN, MLP             |
| C     | **Token Embedding**           | Input Embedding      |
| D     | **Tokenization**              | Tokenizer            |
| E     | **Residual Connection**       | Skip Connection, Add |

**(b) Model type (1P):**

> **Encoder-only transformer** (BERT-style model)

The clue was the **classifier head** at the top of the diagram. A decoder would have a language model head (predicting next token), not a classifier.

### How to Tell Components Apart in a Diagram

If you see a diagram and aren't sure which box is which:

| Visual clue                                                 | It's probably...              |
| ----------------------------------------------------------- | ----------------------------- |
| Box with arrows going from every position to every position | **Multi-Head Self-Attention** |
| Box that processes each position independently              | **Feed-Forward Network**      |
| Arrow that bypasses a box and reconnects after it           | **Residual Connection**       |
| Box at the very bottom, before the transformer blocks       | **Token Embedding**           |
| Box outside/before the model, converting text to numbers    | **Tokenizer**                 |
| Small "Norm" box after addition                             | **Layer Normalization**       |
| Sine/cosine waves or learned vectors added to embeddings    | **Positional Encoding**       |

### Traps and Mistakes

1. **Saying "decoder-only" when there's a classifier head** — A classifier = encoder-only (BERT). A next-token predictor = decoder-only (GPT). Look at what's on top.
2. **Confusing tokenizer with embedding** — Tokenizer splits text into IDs (preprocessing). Embedding converts IDs into vectors (first neural network layer). The exam explicitly hints "not all components are strictly part of the model" — the tokenizer is not part of the neural network.
3. **Forgetting "residual connection"** — The skip arrows are easy to miss. They're a standard component.
4. **Being too vague in (b)** — "Transformer" alone is not enough. The question says "be specific, answer with more than one word." Write "encoder-only transformer" or "BERT-style encoder-only model."

### Exam-Ready Checklist

- [ ] Can name all 5 standard components (attention, FFN, embedding, tokenizer, residual)
- [ ] Can identify encoder-only vs decoder-only vs encoder-decoder from a diagram
- [ ] Know the visual clue: classifier head = encoder-only, LM head = decoder-only
- [ ] Know that the tokenizer is NOT part of the model itself

---

## TOPIC 5: GREEDY vs BEAM SEARCH DECODING (Exams B + C — 6P each)

> **ASKED ON EXAM** — Exam B (6P), Exam C (~6P). NOT on Exam D. Was dropped from the most recent exam, but was on 2/4 exams. May return.

### What Is This About?

This is about **how a language model picks the next word** when generating text. At each step, the model gives you probabilities for every possible next word. The question is: how do you choose?

### Greedy Search: Always Pick the Best

**Greedy search** picks the single most probable token at each step. It never looks ahead — it's purely local.

$$y_t = \arg\max_{y \in V} P(y \mid y_1, y_2, \ldots, y_{t-1})$$

**Example:** Suppose the model generates:

```
Step 1: P("The") = 0.6, P("A") = 0.4
        Greedy picks: "The" (highest)

Step 2: Given "The": P("car") = 0.5, P("truck") = 0.3, P("dog") = 0.2
        Greedy picks: "car" (highest)

Step 3: Given "The car": P("is") = 0.7, P("was") = 0.3
        Greedy picks: "is" (highest)

Result: "The car is"
```

**Problem:** Greedy can miss better overall sequences. Maybe "A truck was" has a higher joint probability than "The car is," but greedy never explores the "A" branch.

### Beam Search: Keep Multiple Candidates

**Beam search** keeps the top $k$ sequences at each step (where $k$ is called the **beam width**). It explores multiple paths simultaneously.

With beam width $k = 2$:

```
Step 1: Keep top 2: "The" (0.6), "A" (0.4)

Step 2: Expand both:
  "The car"   = 0.6 × 0.5 = 0.30
  "The truck"  = 0.6 × 0.3 = 0.18
  "A truck"    = 0.4 × 0.6 = 0.24
  "A car"      = 0.4 × 0.2 = 0.08
  Keep top 2: "The car" (0.30), "A truck" (0.24)

Step 3: Expand both:
  "The car is"    = 0.30 × 0.7 = 0.210
  "The car was"   = 0.30 × 0.3 = 0.090
  "A truck is"    = 0.24 × 0.6 = 0.144
  "A truck was"   = 0.24 × 0.4 = 0.096
  Keep top 2: "The car is" (0.210), "A truck is" (0.144)
```

Beam search finds better sequences than greedy because it explores multiple paths. But it's more expensive (proportional to beam width $k$).

### Key Differences

| Property        | Greedy Search              | Beam Search                               |
| --------------- | -------------------------- | ----------------------------------------- |
| Candidates kept | 1                          | $k$ (beam width)                          |
| Decision        | Local (best at each step)  | Semi-global (best cumulative probability) |
| Speed           | Fast                       | $k \times$ slower                         |
| Quality         | Can miss optimal sequences | Usually finds better sequences            |
| Diversity       | Repetitive, predictable    | Slightly more diverse                     |
| When $k = 1$    | —                          | Equivalent to greedy                      |

### What Does the Exam Ask?

The exam gives you a probability graph (or probability values) and asks:

1. What are the first 3 words generated by **greedy search**?
2. What are the first 3 words generated by **beam search** (with given beam width)?

### Worked Example: Exam B — 6P

**The full exam question:**

> **Task 1: Greedy Decoding vs Beam Search (6 points)**
>
> Given the probability graph below, what will be the first three words generated by the greedy search?
>
> How will this change (what will be the first three words) with beam search?

(The exam provides a probability tree/graph showing conditional probabilities at each step.)

**Solution (from official answers):**

**Greedy Search:** At each step, pick the highest probability branch.

- Result: **"The", "car", "is"**
- These were the locally highest-probability tokens at each step.

**Beam Search:** Keep multiple candidates and select based on cumulative probability.

- Result: **"The", "truck", "is"**
- Even though "car" had higher probability at step 2 than "truck," the sequence through "truck" had higher cumulative probability.

### Exam C Variation

> **Twist from Exam C protocol:** Instead of a graph, the exam gives **conditional probability values as numbers** and you have to construct the search tree yourself before finding the greedy/beam paths.

This just means you do the same process, but you first draw the tree from the numbers.

### Traps and Mistakes

1. **Confusing "highest at each step" (greedy) with "highest cumulative" (beam)** — Greedy only looks at the current step. Beam looks at the product of all probabilities so far.
2. **Not multiplying probabilities in beam search** — Cumulative probability = product of all conditional probabilities in the path. $P(\text{"The truck is"}) = P(\text{The}) \times P(\text{truck}|\text{The}) \times P(\text{is}|\text{The truck})$.
3. **Forgetting to prune in beam search** — At each step, keep only top-$k$ sequences. Don't keep expanding all of them.

### Exam-Ready Checklist

- [ ] Understand greedy = always pick argmax at each step
- [ ] Understand beam = keep top-$k$ by cumulative probability at each step
- [ ] Can trace through a probability graph/tree for both methods
- [ ] Can multiply conditional probabilities to get joint probability of a sequence

---

## SUMMARY: PHASE 2 AT A GLANCE

| Topic          | What It Tests                           | Core Concept                                                                   | Exams          | Est. Points |
| -------------- | --------------------------------------- | ------------------------------------------------------------------------------ | -------------- | ----------- |
| Temperature    | How does randomness work in generation? | $P_T = e^{z/T} / \sum e^{z_j/T}$; $T\!=\!0$ = greedy, $T\!=\!\infty$ = uniform | D + theory B,C | 6P          |
| Cross Entropy  | How do we measure prediction quality?   | $\text{Loss} = -\log(P(\text{correct}))$                                       | D              | 4P          |
| Scaling        | What determines model size and speed?   | Attention is $O(n^2)$; layers are linear; data doesn't change architecture     | D              | 6P          |
| Architecture   | Can you label transformer components?   | Attention, FFN, Embedding, Tokenizer, Residual; encoder vs decoder             | D              | 6P          |
| Greedy vs Beam | How does a model choose the next word?  | Greedy = local argmax; Beam = top-$k$ cumulative                               | B, C           | 6P          |

**Phase 2 total: ~22-28P** depending on which tasks appear.

---

## ACTIVE RECALL QUIZ

**Q1 (2P):** What is the probability distribution at $T=0$ if the $T=1$ probabilities are: cat=0.4, dog=0.35, fish=0.15, bird=0.10?

**Q2 (2P):** Write the formula for temperature-modified sampling.

**Q3 (4P):** The model predicts: apple=0.6, banana=0.3, cherry=0.1. The correct answer is "banana." Compute the cross entropy loss. Write the formula.

**Q4 (1P):** If you double the context length of a transformer, what happens to the FLOPs for predicting one token? Why?

**Q5 (1P):** If you double the training data, what happens to the model's parameter size?

**Q6 (1P):** A transformer diagram has a classifier head on top. Is this encoder-only, decoder-only, or encoder-decoder?

**Q7 (2P):** In beam search with $k=2$: the top-2 sequences after step 1 are "I" (0.6) and "We" (0.4). At step 2, $P(\text{love}|\text{I})=0.5$ and $P(\text{like}|\text{We})=0.8$. What are the cumulative probabilities? Which two survive?

---

### Quiz Answers

**A1:** $T=0$ → all mass on the highest probability token:

| Token | $P(T=0)$ |
| ----- | -------- |
| cat   | **1.0**  |
| dog   | 0.0      |
| fish  | 0.0      |
| bird  | 0.0      |

**A2:**

$$P_T(\text{token}_i) = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}$$

Or equivalently: $P_T(\text{token}_i) = \frac{P(\text{token}_i)^{1/T}}{\sum_j P(\text{token}_j)^{1/T}}$

**A3:**

Formula: $\text{Loss} = -\sum_i y_i \log(p_i)$

Since it's one-hot (correct = banana): $\text{Loss} = -\log(P(\text{banana})) = -\log(0.3) \approx 1.204$

**A4:** FLOPs approximately **quadruple** ($4\times$). Because self-attention is $O(n^2)$ in sequence length — doubling $n$ means $(2n)^2 = 4n^2$.

**A5:** **No change.** Training data doesn't affect model architecture. Parameters are determined by layers, hidden dimension, and vocabulary size.

**A6:** **Encoder-only transformer** (BERT-style). Classifier head = classification task = encoder. Decoder would have a next-token prediction head.

**A7:**

Expand all candidates at step 2:

- "I love" = $0.6 \times 0.5 = 0.30$
- "I [other]" = would need more probabilities...
- "We like" = $0.4 \times 0.8 = 0.32$

The two highest: **"We like" (0.32)** and **"I love" (0.30)** survive. Notice "We" started lower but its strong continuation made it win — this is why beam search outperforms greedy.
