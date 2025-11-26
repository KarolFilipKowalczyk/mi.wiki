## Canonical Name
**Algorithmic Continuation Head**  
(also: *algorithmic head*, *sequence head*, *rule-following head*)

---

## Summary
An **Algorithmic Continuation Head** identifies and extends rule-governed sequences such as ordered lists, progressions, or systematic patterns.  
It enables the model to follow algorithmic structures—like counting, ordered categories, or cyclic sequences—beyond explicit memorization.  
Its defining characteristic is its strong attention to prior items in a learned sequence to derive the correct next step.

---

## Functional Description
An Algorithmic Continuation Head generalizes structured patterns by attending to earlier sequence elements and extracting relationships that define the order. Instead of copying or matching specific tokens, it infers the underlying rule—numerical increment, ordered categories, day-of-week progression, and similar algorithmic templates. It then writes continuation signals into the residual stream that bias the model toward logically consistent next elements.

Key operations include:
- **Sequence-rule extraction**: identifies incremental or categorical relationships across earlier tokens.  
- **Pattern-generalized continuation**: promotes output that fits the inferred ordering rule.  
- **Cyclic structure modeling**: handles wraparound sequences (e.g., Monday → Tuesday → …).  
- **Error correction**: dampens predictions that conflict with the established progression.

These heads operate over moderate attention ranges and depend on earlier lexical structure from local-pattern heads and alignment from induction-supporting components.

---

## Attention Pattern
Typical behavior:

- attention to several earlier sequence elements, not just the most recent one  
- strong emphasis on structurally informative positions that define the rule  
- sparse but deliberate selection of sequence-defining tokens  
- a diagonal “multi-hop” pattern reflecting broader sampling of the ordered set

This reveals a characteristic pattern of attending to multiple points that collectively define an ordering rule.

---

## Typical Depth Range
Algorithmic Continuation Heads are mainly found in:

- [[Depth Model/Middle]]

with occasional extensions into [[Depth Model/Late]] where complex reasoning and pattern consolidation occur.

---

## Behavioral Examples

### Example 1: Day-of-week continuation

**Input:**  
*Monday, Tuesday, Wednesday,*

**Behavior:**  
The head attends to the earlier ordered days to reinforce the weekday progression.

**Effect:**  
The model predicts *Thursday* in accordance with the learned sequence.

---

### Example 2: Incremental numeric sequence

**Input:**  
*1, 3, 5,*

**Behavior:**  
The head identifies the incremental pattern and attends to earlier numbers to reinforce the rule.

**Effect:**  
The model predicts *7* as the next odd number.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]], [[Local Pattern Head\|Head-Types-Local-Pattern-Head]] | [[Completion-Stabilization MLP\|MLP-Types-Completion-Stabilization-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Head\|Head-Types-Induction-Head]], [[Previous-Token Head\|Head-Types-Previous-Token-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |

---

## Notes
- Often emerges after induction heads during training, reflecting a shift from rote repetition to rule-based generalization.  
- Plays a key role in numerical reasoning, category ordering, and structured list continuation.  
- Provides robustness when sequences contain noise or inconsistent spacing.
