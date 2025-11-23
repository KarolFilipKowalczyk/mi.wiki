## Canonical Name
**Delimiter-Normalization Multi-Layer Perceptron (MLP)**  
(also: *punctuation-normalization MLP*, *boundary-delimiter MLP*)

## Summary
The Delimiter-Normalization MLP standardizes how different delimiters (commas, periods, newlines, bullets, brackets, section markers, braces, etc.) are represented in the residual stream. It compresses diverse surface delimiters into a unified set of “boundary-role” feature directions, enabling downstream heads and circuits to handle structure robustly across formatting variations.

---

## Functional Description
- Maps heterogeneous delimiters (`,`, `.`, `?`, `!`, `:`, `;`, dashes, line breaks, markdown bullets, brackets, braces) into a shared boundary-feature space.
- Normalizes inconsistent punctuation into consistent tiers of boundary strength:
  - soft boundaries (commas, semicolons)
  - sentence-level boundaries (period, question mark, exclamation mark)
  - section-level boundaries (double newline, markdown headers, list separators)
- Provides consistent delimiter features for downstream structural, formatting, and routing systems.
- Works closely with lexical-level MLPs to convert raw token-form cues into structural signals.

---

## Typical Depth Range
- Primarily **Early** depth ([[Depth Model/Early]]).  
- May extend toward lower **Middle** depth for specialization in large models.  
- Often adjacent to or layered after [[MLP Types/Lexical-Feature MLP]].

---

## Input & Output Features

### Inputs
- Punctuation and whitespace features from [[MLP Types/Lexical-Feature MLP]].  
- Raw tokens representing delimiters: punctuation, whitespace, list markers, braces, brackets, section markers.  
- Early structural attention context from [[Head Types/Delimiter Head]] and [[Head Types/Boundary Head]].

### Outputs
- Normalized boundary-strength features:
  - soft clause delimiters  
  - sentence delimiters  
  - section/paragraph delimiters  
  - list/enum delimiters  
- Format-invariant boundary roles (e.g., both “newline” and “period” may map to similar strong-boundary subspaces depending on context).

---

## Interaction with Attention Heads
Delimiter-normalized features are consumed heavily by:

- [[Head Types/Delimiter Head]]  
- [[Head Types/Boundary Head]]  
- [[Head Types/Sectioning Head]]  
- [[Head Types/Structural-Block Head]]

These heads use the normalized features to detect and propagate structural boundaries across the sequence.

---

## Associated Mechanisms
This MLP contributes to mechanisms such as:

- [[Mechanisms/Local Pattern Detection]]  
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Content Detection]]

---

## Associated Circuits
The Delimiter-Normalization MLP participates in or supports:

- [[Circuits/Structural-Alignment Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Output-Formatting Circuit]]

---

## Behavioral Examples

### **Example 1 — Comma-separated lists**

**Input:**  
`"You will need: eggs, milk, butter, sugar, and flour."`

**Behavior:**  
- Commas → soft list-delimiter features.  
- Final period → strong sentence-boundary feature.

**Effect:**  
Downstream structural heads correctly interpret list structure despite stylistic variation.

---

### **Example 2 — Periods vs. newlines as equivalent boundaries**

**Input A:**  
`"First, wash the rice. Then, boil the water."`

**Input B:**  
`"First, wash the rice\nThen, boil the water"`

**Behavior:**  
- Periods and newline sequences are mapped to similar strong-boundary features.  

**Effect:**  
The model treats both formats as two procedural steps.

---

### **Example 3 — Markdown bullets vs. inline enumerations**

**Input A:**  
```
- wash the rice
- boil the water
- add salt
```

**Input B:**  
`"1) wash the rice, 2) boil the water, 3) add salt"`

**Behavior:**  
- `-` at line starts → list-item boundary features.  
- `digit + )` patterns → enumeration-delimiter features.

**Effect:**  
Both forms are interpreted as lists by [[Head Types/Sectioning Head]] and formatting circuits.

---

### **Example 4 — Code block braces and structural breaks**

**Input:**  
```
if (x > 0) {
    do_something();
}
```

**Behavior:**  
- `{` and `}` → structural-block boundary features.  
- Semicolons → local statement delimiters.

**Effect:**  
Structural-block heads and formatting circuits maintain correct code scope.

---

## Notes
- Often co-occurs with [[MLP Types/Boundary-Signal MLP]], which handles higher-level semantic boundaries.  
- Large models may split this into multiple specialized MLPs (punctuation vs. list vs. code delimiters).  
- Plays a central role in making the model robust to formatting changes across domains (prose, markdown, code, tables).
