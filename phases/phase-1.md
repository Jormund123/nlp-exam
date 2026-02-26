# Phase 1: Core Computational Tasks (~30P)

These are the calculation tasks that repeat across almost every exam. Once you understand the process, they become mechanical free points.

---

## TOPIC 1: COSINE SIMILARITY (4/4 EXAMS — ALWAYS TESTED)

> **ASKED ON EXAM** — Exam A (4P), Exam B (4P), Exam C (~5P), Exam D March 2025 (7P). The only task tested on every single exam.

### What Is Cosine Similarity?

In NLP, we represent words (or documents) as **vectors** — lists of numbers. The question then becomes: **how similar are two words?** We answer this by measuring how similar their vectors are.

Cosine similarity measures the **angle** between two vectors. Imagine two arrows pointing from the origin:
- If they point in the **same direction** → very similar (cosine = 1)
- If they point at **right angles** → unrelated (cosine = 0)
- If they point in **opposite directions** → opposite meaning (cosine = -1)

We don't care about how long the arrows are (magnitude), only about **direction**. That's why cosine similarity is useful — a word that appears 10 times in a document and one that appears 100 times can still be "similar" if they appear in similar contexts.

### What Does the Exam Ask You to Do?

The exam gives you 2-3 words, each represented as a vector (list of numbers). It asks:

1. **"Compute the cosine similarity between each pair"** → Do the math
2. **"Write the formula you used"** → Write the formula (1P free)
3. **"What does the result tell you?"** → Explain which words are similar and why

### Where Do the Vectors Come From?

This varies across exams — but the **process is identical** regardless:

| Exam | Where the vectors come from | Example |
|------|-----------------------------|---------|
| A, B | **Word frequency vectors** from a term-document table (how often a word appears in each document) | "car" = (1, 0, 1) means: appears 1× in doc1, 0× in doc2, 1× in doc3 |
| C | **Document vectors** from the same table but transposed | Doc1 = (2, 1, 1, 1, ...) is the frequency of each word in that document |
| D | **Neural word embeddings** — pre-trained vectors given directly | "red" = (0.5, 0.5, -0.5) — these come from training, you don't compute them |

**It doesn't matter where the vectors come from.** Once you have two vectors, the process is always the same three steps.

### The Process (3 Steps)

Let's say you're given two vectors:
- $\vec{A} = (a_1, a_2, a_3)$
- $\vec{B} = (b_1, b_2, b_3)$

**Step 1: Dot Product** — Multiply corresponding elements and add them up.

$$\vec{A} \cdot \vec{B} = a_1 \times b_1 + a_2 \times b_2 + a_3 \times b_3$$

This gives you a single number. If it's positive, the vectors generally point the same way. If negative, they point away from each other.

**Step 2: Magnitudes** — Find the "length" of each vector.

$$\|\vec{A}\| = \sqrt{a_1^2 + a_2^2 + a_3^2}$$

$$\|\vec{B}\| = \sqrt{b_1^2 + b_2^2 + b_3^2}$$

This is just: square each element, add them up, take the square root.

**Step 3: Divide** — The cosine similarity is the dot product divided by the product of magnitudes.

$$\cos(\vec{A}, \vec{B}) = \frac{\vec{A} \cdot \vec{B}}{\|\vec{A}\| \times \|\vec{B}\|}$$

That's it. Three steps. The full formula to write on the exam:

$$\cos(\vec{A}, \vec{B}) = \frac{\sum_{i} A_i \times B_i}{\sqrt{\sum_{i} A_i^2} \times \sqrt{\sum_{i} B_i^2}}$$

### The Value You Get — What Does It Mean?

| Value | Meaning | Plain English |
|-------|---------|---------------|
| +1 | Vectors point in the exact same direction | These words are used in identical contexts |
| 0 | Vectors are perpendicular | These words are completely unrelated |
| -1 | Vectors point in opposite directions | These words are used in opposite contexts |

**Important distinction:**
- If vectors are **word counts** (all values ≥ 0), the result is always between **0 and 1** (you can't have a negative count)
- If vectors are **neural embeddings** (values can be negative), the result is between **-1 and 1**

Exam D specifically asks "What values can cosine similarity take?" — answer **-1 to +1** for embeddings.

### Worked Example: Exam D (March 2025) — 7P

**The full exam question:**

> **Task 5: Cosine similarity (7P)**
>
> Suppose I have the following neural word embeddings:
>
> | Token | Embedding vector |
> |-------|-----------|
> | red | (0.5, 0.5, -0.5) |
> | green | (-0.4, -0.3, 0.5) |
> | grass | (-0.3, 0.0, 0.3) |
>
> a) Compute the cosine similarity between each pair of embeddings. Write down the formula that you used. (4P)
>
> b) What values can cosine similarity take? (1P)
>
> c) Interpret the results from a). What do they tell you about these words? (2P)

**Solution:**

There are 3 pairs to compute: (red, green), (red, grass), (green, grass).

---

**Pair 1: cos(red, green)**

Step 1 — Dot product: multiply element-by-element, then add:

$$\vec{red} \cdot \vec{green} = (0.5)(-0.4) + (0.5)(-0.3) + (-0.5)(0.5) = -0.2 + (-0.15) + (-0.25) = -0.6$$

Step 2 — Magnitudes: square each element, add, take square root:

$$\|\vec{red}\| = \sqrt{0.5^2 + 0.5^2 + (-0.5)^2} = \sqrt{0.25 + 0.25 + 0.25} = \sqrt{0.75} = 0.866$$

$$\|\vec{green}\| = \sqrt{(-0.4)^2 + (-0.3)^2 + 0.5^2} = \sqrt{0.16 + 0.09 + 0.25} = \sqrt{0.50} = 0.707$$

Step 3 — Divide:

$$\cos(\text{red}, \text{green}) = \frac{-0.6}{0.866 \times 0.707} = \frac{-0.6}{0.612} = -0.98$$

**Result: −0.98** → Very dissimilar. Red and green point in almost opposite directions in the embedding space.

---

**Pair 2: cos(red, grass)**

Step 1 — Dot product:

$$\vec{red} \cdot \vec{grass} = (0.5)(-0.3) + (0.5)(0.0) + (-0.5)(0.3) = -0.15 + 0 + (-0.15) = -0.3$$

Step 2 — Magnitudes:

$$\|\vec{red}\| = 0.866 \quad \text{(already computed)}$$

$$\|\vec{grass}\| = \sqrt{(-0.3)^2 + 0^2 + 0.3^2} = \sqrt{0.09 + 0 + 0.09} = \sqrt{0.18} = 0.424$$

Step 3 — Divide:

$$\cos(\text{red}, \text{grass}) = \frac{-0.3}{0.866 \times 0.424} = \frac{-0.3}{0.367} = -0.82$$

**Result: −0.82** → Dissimilar. Red and grass are used in different contexts.

---

**Pair 3: cos(green, grass)**

Step 1 — Dot product:

$$\vec{green} \cdot \vec{grass} = (-0.4)(-0.3) + (-0.3)(0.0) + (0.5)(0.3) = 0.12 + 0 + 0.15 = 0.27$$

Step 2 — Magnitudes:

$$\|\vec{green}\| = 0.707 \quad \text{(already computed)}$$

$$\|\vec{grass}\| = 0.424 \quad \text{(already computed)}$$

Step 3 — Divide:

$$\cos(\text{green}, \text{grass}) = \frac{0.27}{0.707 \times 0.424} = \frac{0.27}{0.300} = 0.90$$

**Result: 0.90** → Very similar! Green and grass point in nearly the same direction.

---

**Summary of results:**

| Pair | Cosine Similarity | Interpretation |
|------|------------------|----------------|
| red, green | −0.98 | Very dissimilar (opposite contexts) |
| red, grass | −0.82 | Dissimilar |
| green, grass | +0.90 | Very similar (related concepts) |

**How to write the interpretation on the exam (2P):**

> "Green and grass have the highest similarity (0.90), reflecting that they are semantically related concepts — grass is green. Red is dissimilar to both green (−0.98) and grass (−0.82), indicating it occupies a different area of the semantic space. The embeddings successfully capture meaningful word relationships."

### Worked Example: Exam B — 4P (Word Frequency Vectors)

**The full exam question:**

> **Task 4: Cosine similarity (4 points)**
>
> a) Given the word frequency vectors from exercise 2, compute the cosine similarity between the words "The" and "car", and between the words "car" and "truck".
>
> b) What does the result tell you about the similarity of these words?

**Solution:**

**Given vectors (from the table):**

- $\vec{\text{The}} = (2, 1, 1)$ → appears 2× in doc1, 1× in doc2, 1× in doc3
- $\vec{\text{car}} = (1, 0, 1)$ → appears 1× in doc1, 0× in doc2, 1× in doc3
- $\vec{\text{truck}} = (0, 1, 0)$ → appears 0× in doc1, 1× in doc2, 0× in doc3

**cos(The, car):**

$$\vec{\text{The}} \cdot \vec{\text{car}} = 2(1) + 1(0) + 1(1) = 2 + 0 + 1 = 3$$

$$\|\vec{\text{The}}\| = \sqrt{4 + 1 + 1} = \sqrt{6} = 2.449 \qquad \|\vec{\text{car}}\| = \sqrt{1 + 0 + 1} = \sqrt{2} = 1.414$$

$$\cos(\text{The}, \text{car}) = \frac{3}{2.449 \times 1.414} = \frac{3}{3.464} = 0.87$$

**cos(car, truck):**

$$\vec{\text{car}} \cdot \vec{\text{truck}} = 1(0) + 0(1) + 1(0) = 0$$

$$\cos(\text{car}, \text{truck}) = \frac{0}{\text{anything}} = 0$$

Note: When the dot product is 0, cosine similarity is 0 regardless of magnitudes. You don't even need to calculate the magnitudes.

**Interpretation:** "The" and "car" appear in similar documents (high similarity of 0.87). "car" and "truck" never appear in the same document (similarity of 0, completely orthogonal). This shows TF vectors can capture document co-occurrence patterns.

### How the Question Changes Across Exams

| Exam | Vectors come from | Values in vectors | Cosine range | Special sub-question |
|------|------------------|-------------------|-------------|---------------------|
| A | Word-frequency table (5 docs) | Non-negative integers | 0 to 1 | Just compute + interpret |
| B | Word-frequency table (3 docs) | Non-negative integers | 0 to 1 | Just compute + interpret |
| C | Document vectors (transposed table) | Non-negative integers | 0 to 1 | Similarity between docs, not words |
| D | Neural embeddings (given directly) | **Positive AND negative** floats | **-1 to +1** | "What values can cosine similarity take?" (1P) |

**The process is always the same: dot product → magnitudes → divide → interpret.**

### Traps and Mistakes

1. **Saying range is "0 to 1" when given embeddings** → Wrong. Embeddings can have negative values, so range is -1 to +1. (Costs 1P on Exam D)
2. **Arithmetic errors** → The most common issue. Square your values carefully. Remember (−0.5)² = +0.25, not −0.25.
3. **Computing magnitudes once and reusing** → This is actually the RIGHT approach. If you have 3 words, you need 3 magnitudes but 3 pairs. Compute each magnitude once, reuse across pairs. Saves time.
4. **Forgetting to interpret** → The "what does this tell you" sub-question is 1-2P. Always connect to meaning: "similar words are used in similar contexts."

### Exam-Ready Checklist

- [ ] Understand what cosine similarity measures (angle between vectors = how similar)
- [ ] Can perform the 3-step process: dot product → magnitudes → divide
- [ ] Know when range is [0,1] (count vectors) vs [-1,1] (embeddings)
- [ ] Can write a 2-sentence interpretation connecting numbers to word meaning
- [ ] Practice the arithmetic — this is where most points are lost

---

## TOPIC 2: ROUGE-2 RECALL (3/4 RECENT EXAMS)

> **ASKED ON EXAM** — Exam B (5P), Exam C (~5P), Exam D March 2025 (5P). Tested on all 3 recent exams. The formula alone is 1P free.

### What Is ROUGE?

ROUGE stands for **Recall-Oriented Understudy for Gisting Evaluation**. It's a metric for evaluating **how good a summary is** by comparing it to a human-written reference summary.

The basic idea: if a machine-generated summary contains the same words and phrases as a human-written summary, it's probably a good summary.

### What Is ROUGE-2 Specifically?

ROUGE-**2** means we compare using **bigrams** — pairs of consecutive words.

Why bigrams and not individual words? Because word order matters. "The cat sat" and "sat cat the" contain the same words but mean different things. Bigrams capture some of that word order: "the cat" is a bigram, "cat sat" is a bigram. If the same bigrams appear in both summaries, the machine summary preserves the right word sequences.

### What Is "Recall" vs "Precision"?

This is important because the exam **always asks for recall**, not precision.

- **Recall** asks: "Of all the bigrams in the **reference**, how many did the candidate capture?"
  - Denominator = reference bigrams
  - This measures: **completeness** — did the machine summary cover the reference content?

- **Precision** asks: "Of all the bigrams in the **candidate**, how many actually appear in the reference?"
  - Denominator = candidate bigrams
  - This measures: **accuracy** — is the machine summary saying relevant things?

The exam asks for **recall**. The denominator is always **reference** bigrams.

### What Does the Exam Ask You to Do?

The exam gives you:
- One or more **machine-generated summaries** (candidates)
- One or more **human reference summaries**

It asks:
1. **"Calculate the ROUGE-2 recall"** → Count bigrams, find matches, divide
2. **"Give the formula you used"** → Write the formula (1P free)

### The Process (4 Steps)

**Step 1: Extract bigrams from the reference summary.**
A bigram = every pair of consecutive words. For "the cat sat on":
```
(the, cat), (cat, sat), (sat, on) → 3 bigrams
```
The number of bigrams = number of words − 1.

**Step 2: Extract bigrams from the candidate summary.**
Same process.

**Step 3: Count how many candidate bigrams match reference bigrams.**
A match must be **exact** — same two words in the same order. "railways least" does NOT match "railways are" even though they share "railways."

**Step 4: Divide.**

$$\text{ROUGE-2 Recall} = \frac{\text{Number of matching bigrams}}{\text{Total bigrams in reference}}$$

### Worked Example: Exam D (March 2025) — 5P

**The full exam question:**

> **Task 1: Evaluation (5P)**
>
> a) Calculate the ROUGE-2 scores (ROUGE-2 recall) for the following automatically produced story summaries: (4P)
> - "German railways least punctual in Europe"
> - "German railways are the least punctual"
>
> compared to the following human reference summary:
> - "German railways are the least punctual in Europe for third year on record"
>
> b) Give the formula that you used: (1P)

**Solution:**

**Reference:** "German railways are the least punctual in Europe for third year on record"

**Summary 1:** "German railways least punctual in Europe"

**Summary 2:** "German railways are the least punctual"

---

**Step 1: Reference bigrams** (count every consecutive word pair)

| # | Bigram |
|---|--------|
| 1 | (German, railways) |
| 2 | (railways, are) |
| 3 | (are, the) |
| 4 | (the, least) |
| 5 | (least, punctual) |
| 6 | (punctual, in) |
| 7 | (in, Europe) |
| 8 | (Europe, for) |
| 9 | (for, third) |
| 10 | (third, year) |
| 11 | (year, on) |
| 12 | (on, record) |

**Total reference bigrams: 12** (13 words − 1 = 12)

---

**Step 2 & 3: Summary 1 bigrams → check each against reference**

| Summary 1 Bigram | In reference? | Why? |
|-------------------|--------------|------|
| (German, railways) | ✓ YES | Exact match with reference bigram #1 |
| (railways, least) | ✗ NO | Reference has (railways, **are**), not (railways, least) |
| (least, punctual) | ✓ YES | Exact match with #5 |
| (punctual, in) | ✓ YES | Exact match with #6 |
| (in, Europe) | ✓ YES | Exact match with #7 |

**Matching bigrams: 4**

Notice: Summary 1 skipped the words "are the" from the reference. This breaks the bigram chain — "railways least" doesn't exist in the reference, so we lose that match even though both individual words appear.

---

**Step 4: Calculate**

$$\text{ROUGE-2 Recall (Summary 1)} = \frac{4}{12} = \frac{1}{3} \approx 0.333$$

---

**Now for Summary 2:**

| Summary 2 Bigram | In reference? | Why? |
|-------------------|--------------|------|
| (German, railways) | ✓ YES | Match with #1 |
| (railways, are) | ✓ YES | Match with #2 |
| (are, the) | ✓ YES | Match with #3 |
| (the, least) | ✓ YES | Match with #4 |
| (least, punctual) | ✓ YES | Match with #5 |

**Matching bigrams: 5**

$$\text{ROUGE-2 Recall (Summary 2)} = \frac{5}{12} \approx 0.417$$

---

**Key insight:** Summary 2 scores higher even though it's shorter! Why? Because its words appear in the **same consecutive order** as the reference. Summary 1 skipped "are the," which broke the bigram chain. This shows why ROUGE-2 captures more than just "do the same words appear" — it also captures **word order**.

### Worked Example: Exam B — 5P (Multiple References)

**The full exam question:**

> **Task 5: ROUGE score (5 points)**
>
> a) Calculate the ROUGE-2 score (ROUGE-2 recall) for the following automatically produced story summary: (3P)
> - the new iPhone 15 was released with improved battery life
>
> Compared to the following two human reference summaries:
> - the iPhone 15 is released with a better battery
> - the new iPhone 15 was improved by battery life and camera features
>
> b) Write down the formula you used. (1P)

**Solution:**

When there are multiple references, compute ROUGE-2 **against each reference separately**.

---

**Summary bigrams:** (the, new), (new, iPhone), (iPhone, 15), (15, was), (was, released), (released, with), (with, improved), (improved, battery), (battery, life) → **9 bigrams**

**Against Reference 1** (8 bigrams):

Reference 1 bigrams: (the, iPhone), (iPhone, 15), (15, is), (is, released), (released, with), (with, a), (a, better), (better, battery)

| Summary bigram | Match? |
|----------------|--------|
| (the, new) | ✗ — ref has (the, iPhone) |
| (new, iPhone) | ✗ |
| (iPhone, 15) | ✓ |
| (15, was) | ✗ — ref has (15, is) |
| (was, released) | ✗ — ref has (is, released) |
| (released, with) | ✓ |
| (with, improved) | ✗ — ref has (with, a) |
| (improved, battery) | ✗ |
| (battery, life) | ✗ — ref has (better, battery) |

Matches: 2 → **ROUGE-2 Recall vs Ref 1 = 2/8 = 0.25**

---

**Against Reference 2** (11 bigrams):

Reference 2 bigrams: (the, new), (new, iPhone), (iPhone, 15), (15, was), (was, improved), (improved, by), (by, battery), (battery, life), (life, and), (and, camera), (camera, features)

| Summary bigram | Match? |
|----------------|--------|
| (the, new) | ✓ |
| (new, iPhone) | ✓ |
| (iPhone, 15) | ✓ |
| (15, was) | ✓ |
| (was, released) | ✗ — ref has (was, improved) |
| (released, with) | ✗ |
| (with, improved) | ✗ |
| (improved, battery) | ✗ — ref has (improved, by) |
| (battery, life) | ✓ |

Matches: 5 → **ROUGE-2 Recall vs Ref 2 = 5/11 ≈ 0.455**

The summary matches Reference 2 much better because they share more consecutive word sequences.

### How the Question Changes Across Exams

| Exam | Setup | What You Need to Do |
|------|-------|-------------------|
| B | 1 summary vs **2 references** | Compute ROUGE-2 recall against each reference separately |
| C | Very similar to B | Same process |
| D | **2 summaries** vs 1 reference | Compute ROUGE-2 recall for each summary separately |

**The process is always the same: extract bigrams → count matches → divide by reference bigrams.**

### Traps and Mistakes

1. **Using candidate bigrams as denominator** → Wrong. The exam asks for **recall**, so the denominator is **reference** bigrams. If you use candidate bigrams, you're computing precision.
2. **Partial bigram matching** → "railways least" does NOT match "railways are". Both words in the bigram must match exactly, in order.
3. **Miscounting bigrams** → A sentence with N words has exactly N−1 bigrams. Count carefully.
4. **Forgetting the formula sub-question** → Writing "ROUGE-2 Recall = matching bigrams / total reference bigrams" is 1 free point. Don't forget it.

### Exam-Ready Checklist

- [ ] Understand what ROUGE-2 measures (bigram overlap between candidate and reference)
- [ ] Know that "recall" means denominator = **reference** bigrams
- [ ] Can systematically extract all bigrams from a sentence (words − 1)
- [ ] Can carefully check each candidate bigram against reference bigrams (exact match only)
- [ ] Can handle both "multiple references" and "multiple summaries"

---

## TOPIC 3: BYTE PAIR ENCODING — BPE (3/4 RECENT EXAMS)

> **ASKED ON EXAM** — Exam B (8P), Exam C (~6P), Exam D March 2025 (6P). Recent exams add `<UNK>` handling.

### What Is BPE?

Before a language model can process text, it needs to break text into **tokens** — the basic units it works with. There are three approaches:

| Approach | How It Splits | Problem |
|----------|--------------|---------|
| **Word-level** | "I love cats" → ["I", "love", "cats"] | Vocabulary is huge. Unseen words (like "cats!" or "loving") can't be handled |
| **Character-level** | "cats" → ["c", "a", "t", "s"] | Vocabulary is tiny but sequences become very long, and individual characters carry little meaning |
| **Subword (BPE)** | "cats" → ["cat", "s"] | Best of both worlds: common words stay whole, rare words split into meaningful pieces |

BPE (Byte Pair Encoding) is the most common subword tokenization method. It's used by GPT, BERT, and most modern LLMs.

### The Core Idea

BPE **learns** which character sequences to merge by looking at a training corpus. It starts with individual characters and repeatedly merges the most frequent adjacent pair into a new token.

Think of it like this: if "t" and "h" appear next to each other very often, BPE learns "th" as a token. If "th" and "e" appear together often after that, it learns "the" as a token. Common words gradually get built up from characters.

### What Does the Exam Ask You to Do?

The exam gives you:
- A small **corpus** (1-2 sentences)
- A starting **character vocabulary**
- Sometimes an **\<UNK\>** token for unknown characters

It asks:
1. **Part (a): "What are the first 3 token merges?"** → Run the BPE algorithm for 3 iterations, showing your work
2. **Part (b): "Tokenize this new sentence"** → Apply the learned merge rules to split a new sentence into tokens

### The Algorithm Step by Step

**Setup:** Split every word in the corpus into individual characters.

**Iteration (repeat for each merge):**

1. **Count** how often each adjacent character pair appears across the entire corpus
   - IMPORTANT: if a word appears multiple times, its pairs count multiple times
2. **Find** the pair with the highest frequency
3. **Merge** that pair into a single new token everywhere in the corpus
4. **Add** the new token to the vocabulary
5. **Recount** pairs (because merging changes which characters are adjacent)

### Worked Example: Exam D (March 2025) — 6P

**The full exam question:**

> **Task 2: Byte Pair Encoding (6P)**
>
> Consider the corpus "green tea is great tea". We can build a character vocabulary as follows:
>
> [a, e, g, h, i, n, r, s, t, \<SPACE\>, \<UNK\>]
>
> Assume that we always tokenize spaces (\<SPACE\>) separately, i.e. they do not participate in merges.
>
> a) Write the first 3 token merges and the new vocabulary. (4P)
>
> b) Tokenize the sentence "yes i love green tea" using the vocabulary and merge rules from a) (2P)

**Solution:**

#### Part (a): Finding the 3 merges

**Setup — Split each word into characters and note how often each word appears:**

| Word | Frequency in corpus | Characters |
|------|-------------------|------------|
| green | 1 | g r e e n |
| tea | **2** | t e a |
| is | 1 | i s |
| great | 1 | g r e a t |

"tea" appears twice ("green **tea** is great **tea**"), so its character pairs count double!

---

**MERGE 1: Count all adjacent pairs**

Go through each word, list every adjacent pair, multiply by word frequency:

| Pair | Where it comes from | Frequency |
|------|-------------------|-----------|
| **e-a** | "t**ea**" (×2) + "gr**ea**t" (×1) | **3** ← highest! |
| t-e | "**te**a" (×2) | 2 |
| g-r | "**gr**een" (×1) + "**gr**eat" (×1) | 2 |
| r-e | "g**re**en" (×1) + "g**re**at" (×1) | 2 |
| e-e | "gr**ee**n" (×1) | 1 |
| e-n | "gre**en**" (×1) | 1 |
| a-t | "gre**at**" (×1) | 1 |
| i-s | "**is**" (×1) | 1 |

**Winner: e + a (frequency 3) → merge into "ea"**

Update the corpus — everywhere "e" and "a" are adjacent, replace with "ea":

| Word | Before | After merge |
|------|--------|-------------|
| green | g r e e n | g r e e n (no change — has "e-e", not "e-a") |
| tea (×2) | t e a | t **ea** |
| is | i s | i s (no change) |
| great | g r e a t | g r **ea** t |

**New vocabulary:** [a, e, **ea**, g, h, i, n, r, s, t, \<SPACE\>, \<UNK\>]

---

**MERGE 2: Recount all adjacent pairs (with the updated corpus)**

This is crucial — after merging, adjacency changes! "tea" used to have pairs (t-e) and (e-a), but now it has just (t-ea) as a single pair.

| Pair | Where it comes from | Frequency |
|------|-------------------|-----------|
| **t-ea** | "**t·ea**" (×2) | **2** |
| **g-r** | "**gr**een" (×1) + "**gr**eat" (×1) | **2** |
| r-e | "g**r·e**en" (×1) | 1 |
| r-ea | "g**r·ea**t" (×1) | 1 |
| ea-t | "gr**ea·t**" (×1) | 1 |
| e-e | "gr**ee**n" (×1) | 1 |
| e-n | "gre**en**" (×1) | 1 |
| i-s | "**is**" (×1) | 1 |

**Tie: t-ea (2) and g-r (2).** When there's a tie, pick either — both are valid. Let's pick **t + ea → "tea"**.

Update corpus:

| Word | Before | After merge |
|------|--------|-------------|
| green | g r e e n | g r e e n (no change) |
| tea (×2) | t ea | **tea** (single token!) |
| is | i s | i s (no change) |
| great | g r ea t | g r ea t (no change — has "ea-t", not "t-ea") |

**New vocabulary:** [a, e, ea, g, h, i, n, r, s, t, **tea**, \<SPACE\>, \<UNK\>]

---

**MERGE 3: Recount pairs**

"tea" is now a single token, so it contributes no pairs at all.

| Pair | Where it comes from | Frequency |
|------|-------------------|-----------|
| **g-r** | "**gr**een" + "**gr**eat" | **2** ← highest! |
| r-e | "green" | 1 |
| r-ea | "great" | 1 |
| ea-t | "great" | 1 |
| e-e | "green" | 1 |
| e-n | "green" | 1 |
| i-s | "is" | 1 |

**Winner: g + r (frequency 2) → merge into "gr"**

Update corpus:

| Word | Before | After merge |
|------|--------|-------------|
| green | g r e e n | **gr** e e n |
| tea (×2) | tea | tea (no change) |
| is | i s | i s (no change) |
| great | g r ea t | **gr** ea t |

**Final vocabulary after 3 merges:** [a, e, **ea**, g, **gr**, h, i, n, r, s, t, **tea**, \<SPACE\>, \<UNK\>]

**Learned merge rules (in order):**
1. e + a → ea
2. t + ea → tea
3. g + r → gr

---

#### Part (b): Tokenize "yes i love green tea"

Now we apply the merge rules we learned to a **new** sentence that wasn't in the training corpus.

**Step 1: Split each word into characters. If a character isn't in the vocabulary, replace it with \<UNK\>.**

Check each character against the original vocabulary [a, e, g, h, i, n, r, s, t]:

| Word | Characters | Unknown characters? |
|------|------------|-------------------|
| yes | **\<UNK\>**, e, s | 'y' is not in the vocabulary |
| i | i | All known |
| love | **\<UNK\>**, **\<UNK\>**, **\<UNK\>**, e | 'l', 'o', 'v' are not in the vocabulary |
| green | g, r, e, e, n | All known |
| tea | t, e, a | All known |

**Step 2: Apply learned merge rules, in the order they were learned.**

This is important: you don't apply all merges at once. You go through them in order: first rule 1, then rule 2, then rule 3.

**Apply merge 1 (e + a → ea):**
- "yes" = \<UNK\> e s → no "e-a" pair → no change
- "i" = i → no change
- "love" = \<UNK\> \<UNK\> \<UNK\> e → no "e-a" pair → no change
- "green" = g r e e n → has "e-e" not "e-a" → no change
- "tea" = t e a → has "e-a"! → t **ea**

**Apply merge 2 (t + ea → tea):**
- "tea" = t ea → has "t-ea"! → **tea**
- Everything else: no "t-ea" pair → no change

**Apply merge 3 (g + r → gr):**
- "green" = g r e e n → has "g-r"! → **gr** e e n
- Everything else: no "g-r" pair → no change

**Final tokenized sentence (with \<SPACE\> between words):**

```
[<UNK>, e, s, <SPACE>, i, <SPACE>, <UNK>, <UNK>, <UNK>, e,
 <SPACE>, gr, e, e, n, <SPACE>, tea]
```

Notice: "love" becomes 4 tokens (3 unknowns + e) because most of its characters aren't in the vocabulary. "tea" collapses to a single token because it was common in the training corpus. That's BPE working as intended — common sequences become short tokens, rare ones stay long.

### How the Question Changes Across Exams

| Exam | What Changed |
|------|-------------|
| B | No \<UNK\> — all characters present in vocabulary. Simpler version. Just merges + tokenize. |
| C | **Added \<UNK\>** for missing characters in vocabulary. Same merge process. |
| D | \<UNK\> + spaces explicitly excluded from merges + tokenize a NEW sentence not in corpus. |

### Traps and Mistakes

| Mistake | Why It's Wrong | How to Avoid |
|---------|---------------|-------------|
| Not weighting by word frequency | "tea" appears TWICE — its pairs count double. Missing this gives wrong merge order. | Write word frequencies next to each word before counting pairs |
| Not recounting after each merge | Merging changes which characters are adjacent. After merging e+a into "ea" in "great", the pairs change from (r-e, e-a, a-t) to (r-ea, ea-t) | Recount ALL pairs from scratch after every merge |
| Applying all merges at once | Merges must be applied in the order learned: rule 1 first, then rule 2, etc. | Number your merge rules and apply sequentially |
| Trying to merge \<UNK\> tokens | \<UNK\> is a special token — it doesn't participate in merges | Replace unknowns first, then apply merges to the rest |
| Merging across word boundaries (spaces) | Exam D says "spaces do not participate in merges" — don't merge the last character of one word with the first of the next | Only count pairs within the same word |

### Exam-Ready Checklist

- [ ] Understand what BPE does (learns common subword tokens from a corpus)
- [ ] Can count pair frequencies correctly (weight by word frequency!)
- [ ] Can recount pairs after each merge (adjacency changes!)
- [ ] Can handle tied frequencies (pick either, state your choice)
- [ ] Can replace unknown characters with \<UNK\> before applying merges
- [ ] Can apply merge rules in the order they were learned to a new sentence
- [ ] Present steps clearly: show pair frequency table at each iteration

---

## TOPIC 4: TF-IDF (3/4 EXAMS — May Return)

> **ASKED ON EXAM** — Exam A (8P), Exam B (6P), Exam C (~6P). **NOT on Exam D** (March 2025). Was on 3/4 exams so may return.

### What Is TF-IDF?

TF-IDF stands for **Term Frequency × Inverse Document Frequency**. It answers the question: **how important is a specific word to a specific document?**

The intuition has two parts:

**Part 1 — Term Frequency (TF):** If a word appears many times in a document, it's probably relevant to that document. "basketball" appearing 15 times in an article suggests the article is about basketball.

**Part 2 — Inverse Document Frequency (IDF):** But some words appear everywhere — "the", "is", "and" appear in every document. These aren't informative. IDF penalizes words that appear in many documents.

**Combined:** TF-IDF is high when a word appears **frequently in this document** but **rarely in other documents**. That's the sweet spot — the word is both relevant to this document AND distinctive.

### The Formula

$$\text{TF-IDF}(t, d) = \text{TF}(t, d) \times \log\!\left(\frac{N}{\text{DF}(t)}\right)$$

Where:
- $\text{TF}(t, d)$ = how many times term $t$ appears in document $d$
- $N$ = total number of documents in the collection
- $\text{DF}(t)$ = how many documents contain term $t$ (at least 1)

**Alternative formula (also accepted on exam):**

$$\text{TF-IDF}(t, d) = \log(1 + \text{TF}) \times \log\!\left(\frac{N}{\text{DF}}\right)$$

The exam states: "any formula variant is acceptable as long as your formula matches your calculation." Pick one and be consistent.

### Why the Log?

Without the log, a word appearing in 1 out of 100 documents would get IDF = 100, while a word in 50 out of 100 documents gets IDF = 2. That's a 50× difference, which is too extreme. The log compresses this: log(100) ≈ 2, log(2) ≈ 0.3 — a ~7× difference, which better reflects the actual importance gap.

### What Does the Exam Ask You to Do?

The exam gives you:
- 3-5 short documents (1 sentence each)
- 2 words to analyze

It asks:
1. **"Complete the term-document table"** → Count word frequencies in a table (1P)
2. **"Calculate TF-IDF for [word1] and [word2] in document X"** → Apply the formula (4P)
3. **"What does the result tell you?"** → Interpret which word is more informative (1P)

### Worked Example: Exam B — 6P

**The full exam question:**

> **Task 3: TF-IDF (6 points)**
>
> Your dataset consists of three documents. Each of the documents contains only one sentence.
>
> Document 1: The car is driven on the road.
> Document 2: The truck is driven on the highway.
> Document 3: The car is being washed.
>
> a) Complete the term-document table below for documents 1 and 2. (1P)
>
> b) Given the term-document table below, calculate the TF-IDF for the words "truck" and "driven" in document 2. (4P)
>
> c) What does the result tell you about these words? (1P)

**Solution:**

---

**Step 1: Build the term-document table (1P)**

Go through each document and count how many times each word appears:

| Term | Doc 1 | Doc 2 | Doc 3 | DF (how many docs contain it) |
|------|-------|-------|-------|------|
| the | 2 | 1 | 1 | 3 |
| car | 1 | 0 | 1 | 2 |
| is | 1 | 1 | 1 | 3 |
| driven | 1 | 1 | 0 | 2 |
| on | 1 | 1 | 0 | 2 |
| road | 1 | 0 | 0 | 1 |
| truck | 0 | 1 | 0 | 1 |
| highway | 0 | 1 | 0 | 1 |
| being | 0 | 0 | 1 | 1 |
| washed | 0 | 0 | 1 | 1 |

---

**Step 2: Calculate TF-IDF for each word in Doc 2 (4P)**

For "truck" in Doc 2:

$\text{TF} = 1$ (truck appears 1 time in Doc 2), $N = 3$ (3 documents total), $\text{DF} = 1$ (truck in only 1 document)

$$\text{TF-IDF(truck)} = 1 \times \log\!\left(\frac{3}{1}\right) = \log(3) \approx 0.477 \quad \text{(using } \log_{10}\text{)}$$

For "driven" in Doc 2:

$\text{TF} = 1$ (driven appears 1 time in Doc 2), $N = 3$ (3 documents total), $\text{DF} = 2$ (driven in 2 documents)

$$\text{TF-IDF(driven)} = 1 \times \log\!\left(\frac{3}{2}\right) = \log(1.5) \approx 0.176 \quad \text{(using } \log_{10}\text{)}$$

---

**Step 3: Interpret (1P)**

> "Truck has a higher TF-IDF (0.477) than driven (0.176) because truck appears in only 1 document (DF=1), making it highly distinctive and informative for Doc 2. Driven appears in 2 out of 3 documents (DF=2), making it less unique. TF-IDF correctly identifies truck as the more informative word for this document."

### Key Insight: When TF-IDF = 0

If a word appears in **every document**, then $\text{DF} = N$, so:

$$\text{TF-IDF} = \text{TF} \times \log\!\left(\frac{N}{N}\right) = \text{TF} \times \log(1) = \text{TF} \times 0 = 0$$

This is a common exam scenario (Exam A asked about "is" which appears in all 5 documents). The interpretation: **words that appear everywhere are not informative for any specific document.** Words like "the", "is", "a" will always have TF-IDF = 0 or near-zero.

### Log Base — Does It Matter?

No. The exam says any log base is accepted. Common choices:
- $\log_{10}(3) \approx 0.477$
- $\ln(3) \approx 1.099$
- $\log_2(3) \approx 1.585$

All give different numbers but the **relative ordering** stays the same (truck > driven regardless of base). Pick whichever you're comfortable computing by hand. log₁₀ is easiest with a calculator.

### Variations Across Exams

| Exam | What Changed |
|------|-------------|
| A | 5 documents, `log(1+TF)` formula variant, asked about "pen" and "is" |
| B | 3 documents, simple `TF × log(N/DF)`, asked about "truck" and "driven" |
| C | Very similar to B |
| D | **NOT TESTED** — replaced by temperature and scaling tasks |

### Traps and Mistakes

1. **Confusing TF with DF** → TF is the count in ONE specific document. DF is how many documents contain the word at all. These are different things.
2. **Wrong log base panic** → Don't panic about which log base. Any is fine. Just be consistent and state which you're using.
3. **Forgetting that log(1) = 0** → When DF = N, TF-IDF is always 0. Don't compute it the long way — just write "DF = N, so IDF = log(1) = 0, therefore TF-IDF = 0."
4. **Not matching formula to calculation** → If you write `log(1+TF)` in your formula, you must use `log(1+TF)` in your calculation. The exam explicitly says they must match.

### Exam-Ready Checklist

- [ ] Understand what TF-IDF measures (word importance = frequent here, rare elsewhere)
- [ ] Can write the formula from memory
- [ ] Can build a term-document table from given sentences
- [ ] Can compute TF-IDF step by step showing TF, N, DF
- [ ] Know that TF-IDF = 0 when word appears in all documents (and why)
- [ ] Can write a 1-sentence interpretation comparing two words' informativeness

---

## SUMMARY: PHASE 1 AT A GLANCE

| Topic | What It Measures | Core Formula | Exams | Est. Points |
|-------|-----------------|-------------|-------|-------------|
| Cosine Similarity | How similar are two vectors (words)? | $\cos = \frac{\vec{A} \cdot \vec{B}}{\|\vec{A}\| \times \|\vec{B}\|}$ | 4/4 | 4-7P |
| ROUGE-2 Recall | How good is a machine summary? | $\frac{\text{matching bigrams}}{\text{reference bigrams}}$ | 3/4 | 5P |
| BPE | How to split text into subword tokens? | Count pairs → merge most frequent → repeat | 3/4 | 6-8P |
| TF-IDF | How important is a word to a document? | $\text{TF} \times \log\!\left(\frac{N}{\text{DF}}\right)$ | 3/4 | 6-8P |

**Formulas alone = 3 free points** (cosine 1P + ROUGE 1P + TF-IDF 1P).

**Full tasks with computation and interpretation = ~22-24P on any given exam.**

---

## ACTIVE RECALL QUIZ

Try these without looking back. Write your answer as you would on the exam paper.

**Q1 (Concept, 1P):** In plain English, what does cosine similarity measure?

**Q2 (Calculation, 4P):** Given vectors A = (1, 2, 3) and B = (2, 0, 1), compute cos(A, B). Show all steps.

**Q3 (Concept, 1P):** What values can cosine similarity take when using neural word embeddings? What about word count vectors?

**Q4 (Concept, 1P):** In ROUGE-2 recall, what goes in the denominator — the candidate's bigrams or the reference's bigrams? Why?

**Q5 (Calculation, 3P):** Reference: "the cat sat on the mat". Candidate: "the cat is on a mat". Compute ROUGE-2 recall.

**Q6 (Process, 4P):** Given corpus "ab ab bc" with vocabulary [a, b, c], what is the first BPE merge? Show pair counts.

**Q7 (Concept, 1P):** When tokenizing a new sentence with BPE and a character isn't in the vocabulary, what do you do?

**Q8 (Concept, 1P):** What does it mean when a word's TF-IDF score is 0?

---

### Quiz Answers

**A1:** Cosine similarity measures how similar the **direction** of two vectors is — i.e., whether two words (or documents) are used in similar contexts, regardless of magnitude.

**A2:**

Step 1 — Dot product: $\vec{A} \cdot \vec{B} = 1(2) + 2(0) + 3(1) = 2 + 0 + 3 = 5$

Step 2 — Magnitudes: $\|\vec{A}\| = \sqrt{1+4+9} = \sqrt{14} \approx 3.742$ and $\|\vec{B}\| = \sqrt{4+0+1} = \sqrt{5} \approx 2.236$

Step 3 — Divide: $\cos(\vec{A},\vec{B}) = \frac{5}{3.742 \times 2.236} = \frac{5}{8.367} \approx 0.60$

**A3:** Neural embeddings: **-1 to +1** (because values can be negative). Word count vectors: **0 to 1** (because counts are never negative).

**A4:** The **reference's** bigrams go in the denominator. Because it's **recall** — we're measuring how much of the reference content the candidate managed to capture.

**A5:**

Reference bigrams (5): (the,cat), (cat,sat), (sat,on), (on,the), (the,mat)

Candidate bigrams (5): (the,cat), (cat,is), (is,on), (on,a), (a,mat)

Matches: (the,cat) only → 1 match

$$\text{ROUGE-2 Recall} = \frac{1}{5} = 0.2$$

**A6:**
```
Words: "ab" (frequency 2), "bc" (frequency 1)
Pairs:  a-b: 2 (from "ab" × 2)
        b-c: 1 (from "bc" × 1)
First merge: a + b → "ab" (highest frequency: 2)
```

**A7:** Replace it with the **\<UNK\>** (unknown) token before applying any BPE merge rules.

**A8:** The word appears in **every document** in the collection ($\text{DF} = N$), so $\log(N/N) = \log(1) = 0$. The word is not informative for any specific document — it's too common to be distinctive (like "the" or "is").
