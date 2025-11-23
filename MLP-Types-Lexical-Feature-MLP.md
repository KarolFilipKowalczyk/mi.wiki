## Canonical Name
**Lexical-Feature Multi-Layer Perceptron (MLP)**  
(also: *token-feature MLP*, *surface-form MLP*, *lexical-proximity MLP*)

## Summary
The Lexical-Feature MLP refines raw token embeddings into stable lexical features: digit-ness, punctuation markers, casing patterns, affix cues, and word/delimiter clustering. These early lexical representations support downstream heads in the Structural & Boundary, Reasoning, and Safety stacks.

---

## Functional Description
- Extracts surface-form features from embedding space.  
- Detects lexically meaningful dimensions (digits, punctuation, casing, brackets, symbols).  
- Produces “token-category priors” (word / delimiter / number / special-symbol).  
- Normalizes noisy embedding directions into reusable representations.  
- Supports early structural and pattern mechanisms.

## Typical Depth Range
- **Early layers** (relative depth ≈ 0.00–0.15)  
- Matches general Early lexical behavior from the depth model (see [[Depth Model/Early]]).  

---

## Input & Output Features

### **Inputs**
- Raw token embedding (character, subword, morphological information).  
- Early attention context from structural heads.

### **Outputs**
- Lexical feature directions:  
  - digit-ness  
  - punctuation category  
  - uppercase/lowercase patterning  
  - bracket/quote classes  
  - token-boundary likelihood  
- Provides standardized lexical vectors consumed by early structural circuits.

---

## Interaction with Attention Heads

The outputs of this MLP are strong feature inputs for:

- [[Head Types/Delimiter Head]]  
- [[Head Types/Boundary Head]]  
- [[Head Types/Local-Pattern Head]]  
- [[Head Types/Previous-Token Head]]

These heads rely on crisp lexical features to detect boundaries, patterns, and early structure.  
Lexical-Feature MLPs also indirectly support induction precursors and copy-related heads by improving token identity clarity.

---

## Associated Mechanisms

The functions of this MLP contribute to broader mechanisms in:

- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Pattern Completion]]  
- [[Mechanisms/Content Detection]] (via shallow lexical hazard cues)

---

## Associated Circuits

This MLP commonly appears in the early stages of:

- [[Circuits/Induction Circuit]] — improves A→B pattern clarity for induction.  
- [[Circuits/Structural Alignment Circuit]] — supplies punctuation/whitespace structure.  
- [[Circuits/Template-Filling Circuit]] — stabilizes delimiter and field-boundary signals.

---

## Behavioral Examples

### **Example 1 — Digit-ness sharpening**
**Input:**  
`"Room 204 is down the hall."`

**Behavior:**  
The MLP amplifies digit-like features for `2`, `0`, and `4`.  

**Effect:**  
Downstream heads (e.g., Local-Pattern, Number-related routing) treat `"204"` as a cohesive numeric entity rather than three unrelated tokens.

---

### **Example 2 — Punctuation and boundary cues**
**Input:**  
`"Wait... what?!"`

**Behavior:**  
Tokens `.`, `?`, `!` are mapped into strong punctuation-feature dimensions.  

**Effect:**  
Delimiter and Boundary heads detect clause breaks and emotional emphasis reliably instead of treating punctuation as noise.

---

### **Example 3 — Uppercase vs. lowercase discrimination**
**Input:**  
`"NASA launched a probe."`

**Behavior:**  
Uppercase tokens receive boosted “uppercase-feature” activation.  

**Effect:**  
Enhances entity detection for downstream Entity Heads and stabilizes acronym interpretation.

---

### **Example 4 — Structural symbols and code-like text**
**Input:**  
`"if(a > 10){return b;}"`

**Behavior:**  
Symbols `(` `)` `{` `}` `;` are pushed into structural-symbol lexical bins.  

**Effect:**  
Helps Boundary and Structural heads interpret code boundaries and maintain syntactic structure.

---

## Notes
- Often one of the most polysemantic early MLPs; several lexical directions coexist.  
- More specialized in larger models (digit MLPs, punctuation MLPs, symbol MLPs).  
- Highly stable across architectures due to universal lexical demands.
