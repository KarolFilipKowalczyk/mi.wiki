## Canonical Name
**Long-Range Dependency Head**  
(also: *long-range head*, *dependency head*, *distant-context head*)

---

## Summary
A **Long-Range Dependency Head** connects distant parts of a sequence by attending across tens or even hundreds of tokens to maintain syntactic and semantic relationships.  
It enables the model to resolve dependencies that span clauses, paragraphs, or nested structures.  
Its defining characteristic is high-confidence attention to faraway tokens that complete grammatical or discourse relationships.

---

## Functional Description
A Long-Range Dependency Head identifies relationships that require bridging large spans of context, such as subject–verb agreement across nested clauses or connecting a conclusion to its earlier premise. It attends well beyond local windows to find the structurally or semantically relevant distant token. Once identified, it injects dependency signals into the residual stream that help maintain consistency across long contexts, supporting entity tracking, grammatical structure, and discourse coherence.

Key operations include:
- **Distant-link retrieval**: attends to faraway tokens that carry syntactic or semantic relevance.  
- **Clause-level dependency tracking**: manages relationships across nested or interrupting clauses.  
- **Discourse continuity stabilization**: maintains coherence across long segments of text.  
- **Structural alignment**: reinforces connections needed for correct parsing and interpretation.

These heads operate over large receptive fields and often collaborate with coreference and state-tracking mechanisms.

---

## Attention Pattern
Typical behavior:

- strong attention to tokens far behind the current position (20–100+ tokens)  
- selective focus on syntactically or semantically relevant distant anchors  
- minimal attention to adjacent content unless structurally required  
- long diagonal streaks or isolated distant peaks in attention maps

---

## Typical Depth Range
Long-Range Dependency Heads are mainly found in:

- [[Depth Model/Middle]]

with downstream consolidation sometimes occurring in [[Depth Model/Late]].

---

## Behavioral Examples

### Example 1: Nested clause agreement

**Input:**  
*The book that Alice mentioned that Bob recommended was excellent.*

**Behavior:**  
*was* attends strongly to *book*, skipping over two embedded clauses.

**Effect:**  
The model maintains correct subject–verb agreement across long distance.

---

### Example 2: Discourse-level linking

**Input:**  
*After several paragraphs of explanation... Therefore,*

**Behavior:**  
*Therefore* attends to the earlier thesis or claim that it aims to conclude.

**Effect:**  
The model produces a coherent conclusion aligned with earlier content.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Memory & Dependency** (PRIMARY) | [[Long-Range Dependency Mechanism\|Mechanisms-Long-Range-Dependency]] | [[Coreference Head\|Head-Types-Coreference-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Reference-Resolution Head\|Head-Types-Reference-Resolution-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Critical for maintaining grammatical and semantic structure over long spans.  
- Enables models to handle deeply nested clauses and multi-paragraph reasoning.  
- Works jointly with coreference and state-tracking heads for full contextual integration.
