## Canonical Name
**Relative-Position Head**  
(also: *contextual-position head*, *distance head*, *offset head*)

---

## Summary
A **Relative-Position Head** computes and encodes the distance relationships between tokens, allowing the model to understand how far apart elements are within a structured span.  
It enables grammatically and structurally informed behaviors such as agreement, scope tracking, and position-dependent formatting.  
Its defining role is providing dynamic, context-aware positional signals that complement static positional embeddings.

---

## Functional Description
Relative-Position Heads determine how tokens relate to one another in terms of distance and structural scope. They compute offset-sensitive relationships—such as “one token back,” “two tokens ahead,” or “within the same sentence”—and write these relational cues into the residual stream. This allows later components to apply different behaviors depending on whether tokens share a local context or cross a structural boundary.

Key operations include:
- **Distance Computation**: calculates relative offsets between the current token and many candidate positions.  
- **Scope Awareness**: interprets boundaries (sentence, paragraph, list item) to contextualize the offset.  
- **Locality Weighting**: amplifies tokens within relevant relative ranges and suppresses distant or out-of-scope positions.  
- **Position-Type Differentiation**: distinguishes functional positions such as “start of sentence” or “end of block.”

These heads operate across short- to mid-range spans and coordinate closely with delimiter and boundary heads to align positional reasoning with structural cues.

---

## Attention Pattern
Typical behavior:

- strong attention to tokens at specific offsets (e.g., ±1, ±2, ±3 positions)  
- selective attention to positions at the start or end of structural units  
- reduced attention to distant, unrelated positions  
- characteristic diagonal bands reflecting offset-based targeting

This produces the visual signature of offset-specific diagonals across multiple distances.

---

## Typical Depth Range
Relative-Position Heads are mainly found in:

- [[Depth Model/Middle]]

with Early-layer cooperation when interpreting delimiter signals.

---

## Behavioral Examples

### Example 1: Grammatical offset reasoning
**Input:**  
*The quick brown fox jumps over the dog.*

**Behavior:**  
The head computes offsets around the verb to identify subject and object positions.

**Effect:**  
Downstream components maintain correct grammatical relationships.

---

### Example 2: Boundary-aware distance handling
**Input:**  
*Title↵↵This section describes…*

**Behavior:**  
The head treats tokens after the double newline as positionally distant despite short raw offsets.

**Effect:**  
The model avoids linking content across sections improperly.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Structural & Boundary** (PRIMARY) | [[Local Pattern Detection\|Mechanisms-Local-Pattern-Detection]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Boundary Head\|Head-Types-Boundary-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Local Pattern Detection\|Mechanisms-Local-Pattern-Detection]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Skip-Trigram Head\|Head-Types-Skip-Trigram-Head]] | [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Long-Range Retrieval Circuit\|Circuits-Long-Range-Retrieval-Circuit]] |

---

## Notes
- Provides dynamic, context-sensitive positional information beyond fixed positional encodings.  
- Essential for models handling multi-sentence or multi-paragraph structures.  
- Often participates in circuits requiring offset reasoning, such as syntactic agreement or structural navigation.
