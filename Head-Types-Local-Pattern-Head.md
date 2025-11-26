# Head-Types-Local-Pattern-Head.md

## Canonical Name
**Local Pattern Head**  
(also: *char-level head*, *n-gram head*, *pattern head*)

---

## Summary
A **Local Pattern Head** detects short-range character-level and subword patterns by attending to tokens within a narrow neighborhood.  
It enables recognition of morphology, punctuation structure, casing, and repeated micro-patterns that support early linguistic processing.  
Its defining characteristic is a tightly localized attention window focused on adjacent or near-adjacent positions.

---

## Functional Description
A Local Pattern Head identifies fine-grained structural regularities by attending primarily to nearby tokens and subword components. It extracts morphological and orthographic patterns that help the model understand spelling, capitalization, punctuation, and short symbolic sequences. These heads act early in the computation to supply foundational lexical signals.

Key operations include:
- **Subword pattern detection**: identifies affixes, repeated character shapes, and multi-token word fragments.  
- **Morphology extraction**: distinguishes forms such as *-ing*, *-ed*, or plural markers.  
- **Punctuation structure reading**: interprets commas, parentheses, quotes, and local syntax markers.  
- **Micro-pattern alignment**: highlights repeated or unusual local structures for downstream mechanisms.

These heads operate over extremely short ranges—usually 1–3 tokens—and rely on dense local attention peaks rather than global patterns.

---

## Attention Pattern
Typical behavior:

- strong attention to the immediately adjacent tokens (±1 or ±2 positions)  
- selective attention to subword boundaries and morphological markers  
- negligible attention beyond a small neighborhood  
- distinctive banded local patterns forming horizontal clusters in attention maps

The signature is a compact, high-intensity window centered around the current token.

---

## Typical Depth Range
Local Pattern Heads are mainly found in:

- [[Depth Model/Early]]

with some presence in lower [[Depth Model/Middle]] layers when supporting induction or repetition-sensitive circuits.

---

## Behavioral Examples

### Example 1: Morphological pattern detection

**Input:**  
*organizATION’s unusual casing pattern confused readers.*

**Behavior:**  
The head attends to adjacent subword pieces to identify the irregular capitalization and morphological boundaries.

**Effect:**  
The model normalizes or interprets the casing correctly for downstream semantic processing.

---

### Example 2: Punctuation-driven structure cueing

**Input:**  
*He opened the door (quietly).*

**Behavior:**  
The head focuses on nearby parentheses and punctuation to mark the embedded clause.

**Effect:**  
Downstream heads receive clear structural cues that the phrase is parenthetical.

---

## Connected

| Stack | Mechanism | Head Types | MLP Types | Circuits |
|-------|-----------|------------|-----------|----------|
| **Reasoning & Algorithmic** (PRIMARY) | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]] | [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Duplicate-Token Head\|Head-Types-Duplicate-Token-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]], [[Latent-Feature MLP\|MLP-Types-Latent-Feature-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Memory & Dependency** (SECONDARY) | [[Entity Tracking Mechanism\|Mechanisms-Entity-Tracking]] | [[Coreference Head\|Head-Types-Coreference-Head]] | [[Entity-Integration MLP\|MLP-Types-Entity-Integration-MLP]] | [[Entity Tracking Circuit\|Circuits-Entity-Tracking-Circuit]] |

---

## Notes
- Supports induction by refining repeated-token signals at a subword level.  
- Critical for handling noisy or non-standard text, code, and symbolic tokens.  
- One of the earliest pattern-recognition heads to emerge during training.
