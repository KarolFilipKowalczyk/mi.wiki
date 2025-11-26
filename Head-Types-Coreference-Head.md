## Canonical Name
**Coreference Head**  
(also: *coref head*, *entity-linking head*, *reference-unification head*)

---

## Summary
A **Coreference Head** determines when two different expressions refer to the same underlying entity across a span of text.  
It enables stable entity representations by integrating earlier reference-resolution signals with deeper semantic compatibility.  
Its defining characteristic is targeted attention to prior mentions that share semantic, syntactic, or discourse identity with the current expression.

---

## Functional Description
A Coreference Head unifies entity mentions by attending to earlier expressions that represent the same real-world entity, even when their surface forms differ. It integrates signals from reference-resolution heads with semantic, contextual, and discourse cues, allowing it to identify coreferential relationships across sentences or paragraphs. Once a link is detected, the head writes an entity-binding signal into the residual stream that feeds state-tracking and entity-integration pathways.

Key operations include:
- **Identity linking**: recognizes when different tokens or phrases refer to the same entity.  
- **Semantic compatibility checking**: evaluates role, meaning, and contextual coherence.  
- **Discourse continuity tracking**: follows entities across multi-sentence structures.  
- **Unified entity signaling**: writes persistent identity information for downstream mechanisms.

These heads operate over medium attention ranges and form the core of the model’s entity-coherence machinery.

---

## Attention Pattern
Typical behavior:

- strong attention to earlier mentions of the same entity, even when phrased differently  
- selective attention to semantically compatible phrases over recency alone  
- weak attention to first-time mentions or unrelated entities  
- characteristic long diagonals linking references across sentences

---

## Typical Depth Range
Coreference Heads are mainly found in:

- [[Depth Model/Middle]]

with initial signals provided by [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] in early layers.

---

## Behavioral Examples

### Example 1: Linking varied mentions

**Input:**  
*The CEO announced new policies. The executive emphasized that they were necessary.*

**Behavior:**  
*The executive* attends strongly to *The CEO*, recognizing both as the same entity.

**Effect:**  
The model maintains a unified representation for the CEO across mentions.

---

### Example 2: Pronoun with semantic cues

**Input:**  
*Lara repaired the telescope because she needed it for the experiment.*

**Behavior:**  
*she* attends not only to *Lara* (recency) but also to semantic and discourse cues supporting identity.

**Effect:**  
The model binds *she* to *Lara* as the correct referent.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Coreference Mechanism\|Mechanisms-Coreference]] | [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Long-Range Dependency Head\|Head-Types-Long-Range-Dependency-Head]] | [[Reasoning-Step MLP\|MLP-Types-Reasoning-Step-MLP]] | [[Semantic Disambiguation Circuit\|Circuits-Semantic-Disambiguation-Circuit]] |

---

## Notes
- Forms the core of all multi-sentence entity-coherence capabilities in transformer models.  
- Works jointly with state-tracking heads to maintain entity properties over long ranges.  
- Bridges the gap between local reference resolution and full entity tracking.
