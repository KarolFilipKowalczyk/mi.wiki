## Summary
**Sequential Continuation** is a mechanism where the model extends algorithmic or rule-governed sequences such as numbers, days, alphabets, or ordered lists.  
It enables structured progression by identifying underlying sequence rules and predicting the next element consistent with those rules.  
This mechanism supports many algorithmic behaviors and interacts with deeper reasoning circuits when sequences become complex.

---

## Functional Description
Sequential Continuation identifies systematic progressions in the context—numeric increments, ordered sets, cycles, or deterministic patterns—and uses them to infer the next item in the sequence. Unlike shallow pattern completion, which relies on recent token similarity, this mechanism captures generalizable rules such as +1 increments, alphabetical order, or stepwise procedural patterns.

Sequential Continuation enables:
- continuing numeric and arithmetic progressions  
- extending alphabetic or symbolic sequences  
- predicting next items in cyclical sequences (days, months, seasons)  
- completing ordered procedural steps  
- applying simple algorithmic rules across varied contexts  

It operates through mid-layer attention that extracts the current sequence position and MLP transformations that infer the next element based on abstract rule representations rather than token-level similarity.

---

## Implementation Signals

### Attention
- selective attention to earlier sequence elements to identify their relative positions  
- linking current item representations to structurally similar prior items  
- focus on tokens marking sequence indices (numbers, letters, ordered labels)

### MLPs
- nonlinear transformation encoding increments or positional offsets  
- activation of rule-like features (e.g., +1, next-letter, next-step)

### Depth
Sequential Continuation primarily occurs in **Middle** layers where rule-like transformations emerge between shallow pattern cues and deeper reasoning.  
See: [[Depth Model/Middle]]

---

## Evidence
Documented across models via:
- ablation studies reducing algorithmic continuation accuracy  
- activation patching restoring arithmetic or ordered-sequence continuation  
- probing experiments revealing increment and positional features  
- cross-architecture consistency in sequence-handling heads and MLPs

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Numeric progression

**Input:**  
*4, 5, 6,*

**Mechanism:**  
The mechanism identifies the +1 numeric sequence and applies the continuation rule.

**Output:**  
*7*

---

### Example 2: Days of the week

**Input:**  
*Monday, Tuesday, Wednesday,*

**Mechanism:**  
The mechanism detects the cyclical day-of-week ordering and continues the progression.

**Output:**  
*Thursday*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Algorithmic Continuation Head\|Head-Types-Algorithmic-Continuation-Head]], [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Induction Mechanism\|Mechanisms-Induction]], [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Router Head\|Head-Types-Router-Head]] | [[Routing-Control MLP\|MLP-Types-Routing-Control-MLP]] | [[Semantic Routing Mechanism\|Mechanisms-Semantic-Routing]] | [[Task Mode Circuit\|Circuits-Task-Mode-Circuit]] |

---

## Open Questions
- How robustly can the mechanism generalize to complex or irregular sequences?  
- When does semantic knowledge override algorithmic continuation?  
- How do attention heads balance pattern-based vs. rule-based continuation signals?
