## Canonical Name
**Skip-Trigram Head**  
(also: *skip-gram head*, *flexible-pattern head*)

---

## Summary
A **Skip-Trigram Head** detects non-contiguous local patterns by linking tokens that form parts of a phrase even when separated by intervening text.  
It enables flexible pattern continuation in structures where key elements are spaced apart, supporting more robust pattern completion than simple n-gram matching.  
Its defining signature is selective attention to pattern-relevant tokens separated by small gaps.

---

## Functional Description
A Skip-Trigram Head recognizes structural templates of the form *A … B … C* by attending to earlier tokens that participate in the same multi-part pattern. It identifies phrasal structures, idioms, and templated expressions where important words appear with variable spacing. By aggregating signals from these separated components, the head helps the model produce accurate continuations even when the surface form varies.

Key operations include:
- **Gap-tolerant matching**: attends to pattern elements separated by 1–3 intervening tokens.  
- **Phrasal template detection**: identifies multi-token expressions with flexible internal spacing.  
- **Structural alignment**: reinforces syntactic or idiomatic relationships across gaps.  
- **Continuation cueing**: writes pattern signals that increase probability of the correct following token.

These heads operate on short-to-medium attention ranges and sit between strict local-pattern detection and full induction-based retrieval.

---

## Attention Pattern
Typical behavior:

- selective attention to tokens 1–3 positions away, skipping over intermediates  
- strong attention to structurally relevant but non-adjacent pattern components  
- weak attention to immediate neighbors when they are not part of the pattern  
- diagnostic “staggered diagonal” structure showing jump-over connections

This produces a distinctive pattern where attention hops over intermediate tokens.

---

## Typical Depth Range
Skip-Trigram Heads are mainly found in:

- [[Depth Model/Middle]]

with occasional presence in lower [[Depth Model/Late]] when tied to higher-level completion behavior.

---

## Behavioral Examples

### Example 1: Idiom pattern with gaps

**Input:**  
*not only the data but also the code*

**Behavior:**  
The head attends from *but* to *not* and *only*, identifying the skip-separated idiomatic structure.

**Effect:**  
The model predicts *also* with high confidence, completing the idiom.

---

### Example 2: Flexible phrase structure

**Input:**  
*She decided, after much thought, to leave.*

**Behavior:**  
The head links *decided* to *to leave* while skipping the intervening clause.

**Effect:**  
The model strengthens the prediction of syntactically coherent continuations after long inserts.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]], [[Induction Head\|Head-Types-Induction-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Induction Mechanism\|Mechanisms-Induction]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |

---

## Notes
- Acts as a bridge between literal n-gram matching and more abstract pattern generalization.  
- Frequently co-occurs with induction and local-pattern heads in pattern-sensitive layers.  
- Helps stabilize continuation quality in text with interruptions, parentheticals, or inserted clauses.
