## Canonical Name
**S-Inhibition Head**  
(also: *subject-inhibition head*, *suppressor head*, *IOI suppressor head*)

---

## Summary
An **S-Inhibition Head** suppresses the logit contribution of an incorrect or competing entity—most commonly the *subject* entity in IOI-style patterns.  
It enables the model to avoid predicting the wrong name by down-weighting distractor entities that appear syntactically salient but are not the correct referent.  
Its defining characteristic is negative or low-magnitude attention to the distractor entity and residual-stream updates that reduce its logit likelihood.

---

## Functional Description
An S-Inhibition Head identifies entity candidates that should *not* be predicted in the current context—typically the subject (*S*) in an instruction like “Alice gave Bob the book… Alice thanked…”. It attends to the distractor entity and writes an inhibitory vector into the residual stream, directly reducing the probability of that entity’s token at the output. This complements Name-Mover Heads, which amplify the correct entity.

Key operations include:
- **Distractor identification:** attends to the wrong-but-tempting entity (often the subject).  
- **Negative signal injection:** writes updates that suppress the distractor’s logit contribution.  
- **Competition reduction:** helps ensure the correct entity has higher relative probability.  
- **Coordination with Name-Mover Heads:** supports the IOI Circuit’s amplification/suppression pair.

These heads appear in the later layers, where logits are most sensitive to residual-stream manipulation.

---

## Attention Pattern
Typical behavior:

- attention concentrated on the *incorrect* entity mention  
- weak or negative residual contributions toward that entity’s embedding  
- complementary patterns relative to Name-Mover Heads  
- diagonal or single-peak attention to the distractor, not the correct entity

---

## Typical Depth Range
S-Inhibition Heads are mainly found in:

- [[Depth Model/Late]]

and often co-occur with Name-Mover Heads in the same or adjacent layers.

---

## Behavioral Examples

### Example 1: Classic IOI suppression

**Input:**  
*Alice gave Bob a book. Later, Alice thanked*

**Behavior:**  
The head attends to *Alice* (the subject) and suppresses her token representation.

**Effect:**  
The model avoids predicting *Alice* and favors *Bob* instead.

---

### Example 2: Inhibiting an incorrect candidate

**Input:**  
*Sarah emailed John after Mary introduced them. Sarah wrote to*

**Behavior:**  
The head focuses on *Sarah* (the distractor sender) and inhibits her name.

**Effect:**  
The model’s probability shifts away from *Sarah* and toward the correct recipient.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Semantic Disambiguation\|Mechanisms-Semantic-Disambiguation]] | [[Name-Mover Head\|Head-Types-Name-Mover-Head]], [[Coreference Head\|Head-Types-Coreference-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[IOI Circuit\|Circuits-IOI-Circuit]], [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking\|Mechanisms-Entity-Tracking]] | [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Feature Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Notes
- Works in tandem with Name-Mover Heads: one suppresses the wrong entity, the other amplifies the correct one.  
- Key to preventing IOI errors that arise from grammatical structure (subjects often look “important”).  
- One of the cleanest and most interpretable examples of a *logit suppression mechanism*.
