## Summary
**Local Pattern Detection** is a mechanism where the model identifies short-range token regularities, micro-syntactic fragments, and small structural cues in immediate context.  
It enables recognition of delimiters, repeated pairs, stereotyped phrase transitions, and other local patterns that support higher-level behaviors.  
This mechanism provides foundational cues that feed into pattern completion, induction, structural parsing, and early-stage reasoning.

---

## Functional Description
Local Pattern Detection identifies structural, rhythmic, or repetitive features within a narrow token window. It operates on short spans—typically fewer than five tokens—extracting predictable transitions, delimiter sequences, and micro-grammatical fragments. These lightweight features serve as building blocks for more sophisticated mechanisms that require stable local structure.

Local Pattern Detection enables:
- detecting short repeated sequences or rhythmic patterns  
- identifying delimiters, bullet markers, brackets, and structural tokens  
- recognizing micro-syntactic fragments such as common two- or three-token phrases  
- detecting stereotyped transitions in natural language  
- providing raw cues for deeper pattern or sequence mechanisms  

It relies on short-range attention and early MLP features that convert tiny structural patterns into reusable low-level signals.

---

## Implementation Signals

### Attention
- strong attention to immediately preceding or neighboring tokens  
- preference for delimiter or formatting tokens that signal local structure  
- focus on common token transitions (e.g., function-word pairs)

### MLPs
- generation of micro-grammatical and delimiter-normalization features  
- transformation of repeated-token cues into stable local-pattern embeddings  

### Depth
Local Pattern Detection primarily occurs in **Early** layers, where fast, surface-level structure extraction takes place before deeper mechanisms engage.  
See: [[Depth Model/Early]]

---

## Evidence
Documented across models via:
- ablations removing shallow structural continuity or delimiter recognition  
- activation patching restoring micro-pattern detection behavior  
- probing studies revealing local n-gram and micro-grammar features  
- circuit analyses showing early-layer specialization for local tokens

Methods discussed in:
- [[Multi-Layer Processing]]

---

## Behavioral Examples

### Example 1: Delimiter recognition

**Input:**  
*{ item }*

**Mechanism:**  
The model detects the bracket-like delimiters and identifies the structure as a local grouping pattern.

**Output:**  
*The braces are recognized as a structural delimiter.*

---

### Example 2: Micro-grammatical fragment detection

**Input:**  
*of the*

**Mechanism:**  
The model identifies the frequently occurring two-token English phrase and activates the associated local-grammar features.

**Output:**  
*A common micro-grammatical phrase is detected.*

---

## Connected

| Stack | Implementing Head Types | Implementing MLP Types | Related Mechanisms | Circuits |
|-------|-------------------------|------------------------|-------------------|----------|
| **Structural & Boundary** (PRIMARY) | [[Local Pattern Head\|Head-Types-Local-Pattern-Head]], [[Previous-Token Head\|Head-Types-Previous-Token-Head]], [[Delimiter Head\|Head-Types-Delimiter-Head]] | [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]] | [[Pattern Completion Mechanism\|Mechanisms-Pattern-Completion]], [[Sequential Continuation Mechanism\|Mechanisms-Sequential-Continuation]] | [[Output Formatting Circuit\|Circuits-Output-Formatting-Circuit]], [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]] |
| **Reasoning & Algorithmic** (SECONDARY) | [[Induction Head\|Head-Types-Induction-Head]] | [[Feature-Construction MLP\|MLP-Types-Feature-Construction-MLP]] | [[Induction Mechanism\|Mechanisms-Induction]] | [[Induction Circuit\|Circuits-Induction-Circuit]] |

---

## Open Questions
- How far can local-pattern signals propagate into deeper semantic layers?  
- How does Local Pattern Detection bootstrap mechanisms like Induction or Sequential Continuation?  
- Are certain heads universally specialized for micro-patterns across architectures?  
- How much does tokenization affect local-pattern specialization?
