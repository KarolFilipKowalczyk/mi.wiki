## Canonical Name
**Induction Head**  
(also: *pattern head*, *copy head*, *ICL head*)

---

## Summary
An **Induction Head** detects when the current token matches an earlier token and retrieves the token that followed the earlier occurrence.  
This enables the canonical *A B … A → B* pattern essential for in-context learning, pattern completion, and repeated-structure reasoning.  
Its defining signature is a diagonal A→A attention jump paired with retrieval of the next-token context from the earlier instance.

---

## Functional Description
An Induction Head performs mid-range pattern matching by comparing the current token to all earlier positions and identifying the earliest matching occurrence. Once the match is found, the head retrieves the token immediately following the first occurrence and writes signals that increase the likelihood of predicting the same continuation. This provides a mechanism for learning abstract repetition-based rules.

Key operations include:
- **Repetition detection**: identifies that the current token has appeared earlier in the sequence.  
- **Next-token retrieval**: attends to the token after the earlier match to extract continuation cues.  
- **Pattern generalization**: extends beyond literal matching when semantic similarity suffices.  
- **Continuation reinforcement**: increases probability of repeating the learned mapping.

Induction Heads operate over medium attention ranges and depend on forward-shifted representations provided by [[Previous-Token Head|Head-Types-Previous-Token-Head]] to align positions for retrieval.

---

## Attention Pattern
Typical behavior:

- strong attention from the second occurrence of a token to its first occurrence  
- secondary attention to the token immediately following the first occurrence  
- sparse but precise jumps across the sequence, often spanning 5–50 tokens  
- easily identifiable diagonal “induction jump” linking repeated tokens

This A→A diagonal combined with A→B retrieval is the classic induction signature.

---

## Typical Depth Range
Induction Heads are mainly found in:

- [[Depth Model/Middle]]

with supporting setup from [[Depth Model/Early]] and refinement from [[Depth Model/Late]] in larger models.

---

## Behavioral Examples

### Example 1: Name repetition mapping

**Input:**  
*John likes apples. Mary likes oranges. John likes*

**Behavior:**  
The second *John* attends to the first *John* and then to *apples*, the token that followed it.

**Effect:**  
The model strongly predicts *apples*, completing the learned pattern.

---

### Example 2: Key–value repetition

**Input:**  
*A=B, C=D, A=*

**Behavior:**  
The repeated *A* attends to the earlier *A* and retrieves the value *B*.

**Effect:**  
The model outputs *B*, demonstrating key–value retrieval through induction.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Induction Mechanism\|Mechanisms-Induction]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |

---

## Notes
- One of the most reliably present head types across architectures exhibiting in-context learning.  
- Ablating induction heads causes large drops in few-shot performance and pattern continuation accuracy.  
- Their behavior emerges sharply mid-training, creating a well-known “induction phase transition.”
