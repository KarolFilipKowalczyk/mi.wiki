## Canonical Name
**Formatting-Structure Multi-Layer Perceptron (MLP)**  
(also: *output-structure MLP*, *layout-normalization MLP*, *format-shaping MLP*)

## Summary
The Formatting-Structure MLP produces **abstract structural cues** that govern the layout and organization of the model’s output—lists, paragraphs, sections, code blocks, JSON structures, tables, and multi-line schemas.  
It sits between semantic reasoning and final output formatting, converting high-level intent (e.g., “give steps”, “produce JSON”, “list items”) into **structural feature vectors** that guide formatting heads.

This MLP is crucial for making structured output coherent, stable, and aligned with user instructions.

---

## Functional Description
- Generates structural-feature vectors that represent:
  - list-item boundaries  
  - step numbers vs. bullet points  
  - paragraph breaks  
  - section markers  
  - code-block initiation/termination  
  - JSON key–value pattern expectations  
  - consistent line-by-line schema structure  
- Normalizes ambiguous or inconsistent structure in generated text.
- Converts cues such as:
  - “list the steps”  
  - “in JSON format”  
  - “write a table”  
  - “show a code example”  
  into stable structural representations.
- Works closely with late formatting heads to ensure the output is:
  - well-aligned  
  - syntactically consistent  
  - stable across depth  
  - easy to parse by humans or machines

---

## Typical Depth Range
- Located in **Late** depth (see [[Depth Model/Late]]), where output structure is decided.  
- Sits before final polishing (e.g., [[MLP Types/Response-Polishing MLP]]) and after semantic and reasoning MLPs.  
- Often interacts with other output-formatting components such as:
  - [[MLP Types/Completion-Stabilization MLP]]  
  - [[MLP Types/Style-Modulation MLP]]

---

## Input & Output Features

### Inputs
- Instruction cues from [[MLP Types/Instruction-Cue MLP]].  
- Boundary and delimiter signals from:
  - [[MLP Types/Delimiter-Normalization MLP]]  
  - [[MLP Types/Boundary-Signal MLP]]  
- Semantic structuring cues (e.g., sequence, steps, templates).  
- Attention-head context from:
  - [[Head Types/Output-Schema Head]]  
  - [[Head Types/List-Structure Head]]  
  - [[Head Types/Key–Value-Pairing Head]]  
  - [[Head Types/Structural-Block Head]]

### Outputs
- **Formatting-structure vectors** encoding:
  - hierarchical structure (sections, subsections)  
  - itemized/numbered lists  
  - schema alignment (JSON, YAML-like structures)  
  - table row alignment  
  - code-block boundaries  
  - regular spacing and line breaks  
- Guides the model toward *consistent, predictable formatting*.

---

## Interaction with Attention Heads

Consumed heavily by:

- [[Head Types/Output-Schema Head]]  
- [[Head Types/List-Structure Head]]  
- [[Head Types/Key–Value-Pairing Head]]  
- [[Head Types/Structural-Block Head]]  
- [[Head Types/Completion-Stabilization Head]]  
- [[Head Types/Format-Consistency Head]]

These heads rely on formatting-structure vectors to produce coherent and correctly formatted outputs across multiple lines.

---

## Associated Mechanisms
- [[Mechanisms/Formatting Preparation]]  
- [[Mechanisms/Output Schema Enforcement]]  
- [[Mechanisms/Completion Stabilization]]  
- [[Mechanisms/Multi-Step Inference]] (when reasoning steps map onto output steps)

---

## Associated Circuits
Appears prominently in:

- [[Circuits/Output-Formatting Circuit]]  
- [[Circuits/Structural-Alignment Circuit]]  
- [[Circuits/Template-Filling Circuit]]  
- [[Circuits/Dialogue-Coherence Circuit]] (maintaining structural consistency across turns)

---

## Behavioral Examples

### **Example 1 — Stable multi-step list generation**

**Input:**  
`"Give me three steps to brew tea."`

**Behavior:**  
- Instruction-Cue MLP flags step request.  
- Formatting-Structure MLP activates numbered-list pattern.

**Effect:**  
Model produces a stable 1–2–3 list with appropriate spacing and formatting.

---

### **Example 2 — JSON output consistency**

**Input:**  
`"Return the result in JSON with keys 'name' and 'score'."`

**Behavior:**  
- Formatting-Structure MLP generates **key–value pairing structure**.  
- Output-schema heads rely on this signal to maintain valid braces and colon alignment.

**Effect:**  
Output is valid, stable JSON rather than drifting into near-JSON text.

---

### **Example 3 — Paragraph vs. list disambiguation**

**Input:**  
`"Summarize the article, then list three key points."`

**Behavior:**  
- MLP separates the summary paragraph from the follow-up list.  
- Boundary-Signal MLP helps segment the transition.

**Effect:**  
Output has a paragraph followed by a clean list, not a blended mix.

---

### **Example 4 — Code block structure**

**Input:**  
`"Show me a Python function that reverses a string."`

**Behavior:**  
- Formatting-Structure MLP triggers code-block pattern + indentation cues.  
- Structural-Block Heads maintain internal formatting.

**Effect:**  
Output uses a clean code block with correct indentation and spacing.

---

## Notes
- One of the most important late-stage MLPs for producing machine-readable output.  
- Provides the structural “backbone” for many specialized formatting heads.  
- Often splits into sub-variants in large models (e.g., JSON-structure MLP, code-block MLP, table-row MLP).  
- Works synergistically with:
  - [[MLP Types/Style-Modulation MLP]] (tone/register)  
  - [[MLP Types/Response-Polishing MLP]] (fluency)  
  - [[MLP Types/Completion-Stabilization MLP]] (final stability)
