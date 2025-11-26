## Canonical Name
**Formatting-Structure Multi-Layer Perceptron (MLP)**  
(also: *output-structure MLP*, *layout-normalization MLP*, *format-shaping MLP*)

---

## Summary
The **Formatting-Structure MLP** produces **abstract structural cues** that determine the layout and organizational form of generated output—lists, paragraphs, sections, code-like blocks, table-like rows, and multi-line schemas.  
It translates high-level instructions (e.g., “list the steps”, “format as a table”, “separate sections”) into **structural feature vectors** that other late-stage components use to maintain stable formatting across the output.

This MLP is essential for coherent multi-line, multi-section, and multi-format responses.

---

## Functional Description
The Formatting-Structure MLP constructs **formatting-oriented latent directions** that encode:

- paragraph and section boundaries  
- list-item transitions  
- hierarchical structure (steps, bullets, enumerations)  
- line-by-line alignment cues  
- implicit “schema” expectations for tabular or key–value-style output  
- soft structural hints for code-like or block-formatted text  

It integrates input cues such as:

- user requests for structured output  
- boundary and delimiter patterns  
- task/state signals related to summarizing, listing, describing, or explaining  

It ensures the model’s output formatting is:

- consistent  
- well-separated  
- easy to read  
- stable across extended generations

---

## Typical Depth Range
- Located in **Late** depth  
  (see [[Depth Model/Late]]).  
- Positioned after semantic and reasoning MLPs and before polishing-oriented layers such as:
  - [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]]
  - [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]]

---

## Input & Output Features

### Inputs
- Instructional cues from:
  - [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]]  
- Structural signals from:
  - [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]]  
  - [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]]  
- Semantic and relational context from:
  - [[Bridging Head\|Head-Types-Bridging-Head]]  
  - [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  
  - [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  

### Outputs
- **Formatting-structure vectors**, encoding:
  - expected section or paragraph breaks  
  - structured list patterns (bulleted, numbered, step-wise)  
  - table-like or multi-column alignment hints  
  - block-format cues (e.g., multiline examples)  
  - stable spacing and line-break consistency  

These vectors guide late-stage formatting, structural alignment, and template-consistent generation.

---

## Interaction with Attention Heads
Formatting-structure signals are used by:

- [[Bridging Head\|Head-Types-Bridging-Head]]  
- [[State-Tracking Head\|Head-Types-State-Tracking-Head]]  
- [[Global-Attention Head\|Head-Types-Global-Attention-Head]]  
- [[Explanation Head\|Head-Types-Explanation-Head]]  

These heads rely on structural cues to maintain hierarchical flow, narrative consistency, and structural clarity across multi-line responses.

---

## Behavioral Examples

### Example 1 — Stable multi-step list generation
**Input:**  
*“Give me three steps to brew tea.”*  
**Behavior:**  
Instruction cues activate list-structure vectors; boundaries separate items.  
**Effect:**  
Produces a clean 1–2–3 list with correct spacing.

---

### Example 2 — Table-like formatting consistency
**Input:**  
*“Create a two-column comparison between cats and dogs.”*  
**Behavior:**  
Formatting-Structure MLP produces alignment cues for parallel rows.  
**Effect:**  
Output uses consistent row/column style, even without explicit table syntax.

---

### Example 3 — Paragraph vs. list disambiguation
**Input:**  
*“Summarize the article, then list three key points.”*  
**Behavior:**  
Formatting-structure vectors create a paragraph block followed by a list block.  
**Effect:**  
Well-separated outputs with clear structural transitions.

---

### Example 4 — Code-like block consistency
**Input:**  
*“Show a simple Python function that reverses a string.”*  
**Behavior:**  
Activates block-format and indentation cues, assisted by boundary signals.  
**Effect:**  
Produces cleanly separated code-like text.

---

## Connected

| Stack | Mechanism | Associated Head Types | Associated MLP Types | Circuits |
|-------|-----------|----------------------|----------------------|----------|
| **Formatting & Structure** (PRIMARY) | [[Formatting Preparation Mechanism\|Mechanisms-Formatting-Preparation]], [[Output Schema Enforcement Mechanism\|Mechanisms-Output-Schema-Enforcement]] | [[Bridging Head\|Head-Types-Bridging-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]], [[Explanation Head\|Head-Types-Explanation-Head]] | [[Boundary-Signal MLP\|MLP-Types-Boundary-Signal-MLP]], [[Delimiter-Normalization MLP\|MLP-Types-Delimiter-Normalization-MLP]], [[Instruction-Cue MLP\|MLP-Types-Instruction-Cue-MLP]] | [[Structural Alignment Circuit\|Circuits-Structural-Alignment-Circuit]], [[Template Filling Circuit\|Circuits-Template-Filling-Circuit]] |
| **Dialogue & Narrative** (SECONDARY) | [[Completion Stabilization Mechanism\|Mechanisms-Completion-Stabilization]] | [[Global-Attention Head\|Head-Types-Global-Attention-Head]], [[State-Tracking Head\|Head-Types-State-Tracking-Head]] | [[Response-Polishing MLP\|MLP-Types-Response-Polishing-MLP]], [[Style-Modulation MLP\|MLP-Types-Style-Modulation-MLP]] | [[Dialogue Coherence Circuit\|Circuits-Dialogue-Coherence-Circuit]], [[Narrative Structure Circuit\|Circuits-Narrative-Structure-Circuit]] |

---

## Notes
- A key late-stage MLP for creating **machine-readable structured outputs**.  
- Provides the structural backbone for list stability, schema alignment, and multi-section clarity.  
- Often develops multiple sub-patterns (list structure, table-like structure, block structure) without explicit rubric labels.  
- Works closely with stylistic and polishing MLPs to produce coherent, readable, and instruction-consistent final text.
