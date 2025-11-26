## Canonical Name
**Reference-Resolution Head**  
(also: *pronoun head*, *anaphora head*, *mention head*)

---

## Summary
A **Reference-Resolution Head** links referring expressions—such as pronouns, definite descriptions, and demonstratives—to their most plausible recent antecedents.  
It enables early-stage entity grounding by resolving short-range references before deeper semantic mechanisms refine them.  
Its defining characteristic is strong attention to nearby nouns and noun phrases that match in number, gender, or discourse relevance.

---

## Functional Description
A Reference-Resolution Head identifies candidate antecedents for referring expressions by scanning recent context for nouns or noun phrases that satisfy syntactic and discourse constraints. It prioritizes recency and surface compatibility—such as grammatical number or gender—rather than deep semantic understanding. Once an antecedent is selected, the head writes an initial binding signal into the residual stream that downstream coreference and entity-tracking mechanisms refine.

Key operations include:
- **Antecedent selection**: attends to recent nouns matching the referring expression.  
- **Syntactic compatibility checking**: reinforces number, gender, and determiner consistency.  
- **Local discourse linking**: prioritizes recent, contextually active entities.  
- **Binding initialization**: provides an early reference signal for downstream refinement.

These heads operate over short attention ranges and serve as the earliest layer of the broader reference–coreference pipeline.

---

## Attention Pattern
Typical behavior:

- strong attention from pronouns to nearby candidate noun phrases  
- emphasis on the closest syntactically compatible noun  
- weak attention to distant or incompatible entities  
- compact backward-looking diagonal patterns in attention maps

---

## Typical Depth Range
Reference-Resolution Heads are mainly found in:

- [[Depth Model/Early]]

with refinement later performed by [[Coreference Head|Head-Types-Coreference-Head]] in [[Depth Model/Middle]].

---

## Behavioral Examples

### Example 1: Simple pronoun resolution

**Input:**  
*Alice met Bob. She smiled.*

**Behavior:**  
*She* attends strongly to *Alice*, the nearest gender-compatible antecedent.

**Effect:**  
The model interprets *She* as referring to *Alice*.

---

### Example 2: Resolving a definite description

**Input:**  
*I saw a tall man near the station. The man waved.*

**Behavior:**  
*The man* attends to *a tall man*, prioritizing the closest matching noun phrase.

**Effect:**  
The model correctly links the two mentions as the same entity.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Coreference Head\|Head-Types-Coreference-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Critical for resolving pronouns and definite descriptions before deeper semantic modeling takes place.  
- Highly position-sensitive, relying strongly on recency and syntactic signals.  
- Provides the foundation for medium-depth coreference resolution circuits.
