## Canonical Name
**Delimiter-Normalization Multi-Layer Perceptron (MLP)**  
(also: *punctuation-normalization MLP*, *boundary-delimiter MLP*)

---

## Summary
The **Delimiter-Normalization MLP** converts heterogeneous punctuation and formatting delimiters into unified boundary-feature vectors.  
These normalized representations allow downstream structural and boundary heads to treat commas, periods, newlines, bullets, brackets, and other formatting markers in a consistent way.  
It provides the foundational early-layer boundary signals that support structural alignment, sectioning, and formatting coherence across diverse text styles.

---

## Functional Description
The Delimiter-Normalization MLP maps raw delimiter tokens into a compact, consistent boundary-feature space that expresses the strength and purpose of each delimiter. It smooths over stylistic and formatting variations by converting diverse surface forms into standardized structural cues.

- **Delimiter mapping**, translating punctuation, whitespace, list markers, braces, and section markers into unified roles  
- **Boundary-strength encoding**, differentiating soft clause boundaries, sentence boundaries, and section-level breaks  
- **Format invariance**, treating periods and newlines similarly when they represent equivalent structural boundaries  
- **List and enumeration detection**, aligning bullets, numbering patterns, and separators into shared list-boundary features  
- **Structural normalization**, helping early structural heads recognize code blocks, list blocks, and multi-line formatting  

These normalized boundary features feed into structural MLPs and attention heads that require consistent structural segmentation.

---

## Typical Depth Range
- Primarily active in **Early** depth regions  
  (see [[Depth Model/Early]]).  
- Often appears just after or alongside [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]].

---

## Input & Output Features

### Inputs
- Lexical and surface cues from:
  - [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]]  
- Raw delimiter tokens, including:
  - punctuation, whitespace, bullets, braces, brackets, numbering markers  
- Early structural attention from:
  - [[Delimiter Head\|Head-Types-Delimiter-Head]]  
  - [[Boundary Head\|Head-Types-Boundary-Head]]

### Outputs
- **Normalized boundary-strength features**, such as:
  - soft clause boundaries  
  - sentence boundaries  
  - section or paragraph boundaries  
  - list or enumeration boundaries  
- **Format-invariant delimiter roles**, ensuring that equivalent boundary tokens produce similar structural cues.

---

## Interaction with Attention Heads
The outputs are crucial inputs for:

- [[Delimiter Head\|Head-Types-Delimiter-Head]]  
- [[Boundary Head\|Head-Types-Boundary-Head]]  
- [[Sectioning Head\|Head-Types-Sectioning-Head]]  
- [[Structural-Block Head\|Head-Types-Structural-Block-Head]]

These heads use the normalized boundary vectors to detect structure, track scope, and align segments across the sequence.

---

## Behavioral Examples

### Example 1 — Comma-separated lists
**Input:**  
*You will need: eggs, milk, butter, sugar, and flour.*  
**MLP Operation:**  
*Maps commas to soft list-boundary features and treats the final period as a strong boundary.*  
**Effect:**  
*Structural heads correctly infer list boundaries regardless of formatting variation.*

---

### Example 2 — Periods vs. newlines as equivalent boundaries
**Input A:**  
*First, wash the rice. Then, boil the water.*  
**Input B:**  
*First, wash the rice*  
*Then, boil the water*  
**MLP Operation:**  
*Maps both periods and newline sequences to equivalent strong-boundary vectors.*  
**Effect:**  
*The model interprets both forms as two procedural steps.*

---

### Example 3 — Bullets vs. inline enumerations
**Input A:**  
*- wash the rice  
- boil the water*  
**Input B:**  
*1) wash the rice, 2) boil the water*  
**MLP Operation:**  
*Normalizes bullets and numeric enumerations into list-delimiter vectors.*  
**Effect:**  
*Sectioning heads and structural circuits interpret both as proper lists.*

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Structural & Boundary** (PRIMARY) | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]] | [[Delimiter Head\|Head-Types-Delimiter-Head]], [[Boundary Head\|Head-Types-Boundary-Head]], [[Sectioning Head\|Head-Types-Sectioning-Head]] | [[Lexical-Feature MLP\|MLP-Types-Lexical-Feature-MLP]], [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]], [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |
| **Routing & Relevance** (SECONDARY) | [[Local Pattern Detection Mechanism\|Mechanisms-Local-Pattern-Detection]] | [[Local-Pattern Heads\|Head-Types-Local-Pattern-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]] |

---

## Notes
- Often paired with [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] for multi-level boundary interpretation.  
- Larger models may split delimiter processing into multiple specialized MLPs for punctuation vs. structural tokens.  
- A key driver of robustness to formatting changes across prose, markdown, lists, and code.  
